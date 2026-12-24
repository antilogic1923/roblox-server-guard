# ServerGuard (Roblox Luau)

A server-side defensive ModuleScript for movement anomaly signals and guarded `RemoteEvent` handlers. It is intentionally not an automatic ban system: detections are noisy evidence, and enforcement should be based on server-side game state and reviewable policy.

## Install

1. In Roblox Studio, create a **ModuleScript** named `ServerGuard` under `ServerScriptService` and replace its contents with `ServerGuard.lua`.
2. Create a normal **Script** beside it, for example `ServerBootstrap`, and initialize the module:

```lua
local ServerGuard = require(script.Parent.ServerGuard)

ServerGuard.Flagged:Connect(function(player, reason, score)
	warn(("ServerGuard signal: %s (%s; score %.2f)"):format(player.Name, reason, score))
	-- Apply your own server-side policy. Do not ban on a single heuristic.
end)

ServerGuard.Start({
	MovementEnabled = true,
	DefaultMaxSpeed = 24,
	OnFlagged = function(player, reason, score)
		-- Optional server-only callback for logging or escalation.
	end,
})
```

`Start` is explicit because a ModuleScript does not execute until something requires it. Do not put this module in `ReplicatedStorage` or require it from a `LocalScript`.

## Guarding a RemoteEvent

Register each event on the server and make the validator check both shape and game-specific authorization. The handler should derive currency, damage, ownership, and rewards from server state rather than accept client claims.

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local PurchaseRequest = ReplicatedStorage.Remotes.PurchaseRequest

ServerGuard.ProtectRemoteEvent(
	PurchaseRequest,
	"purchase",
	function(player, itemId)
		return type(itemId) == "string"
			and #itemId <= 48
			and ServerCatalog[itemId] ~= nil,
		"unknown item"
	end,
	function(player, itemId)
		local item = ServerCatalog[itemId]
		-- Re-check balance, eligibility, and inventory capacity here on the server.
		-- Charge and grant the item from server-owned state.
	end
)
```

The helper applies a per-player token bucket by event key, limits argument counts/string lengths, total table entries and nesting, then invokes a custom validator before the handler. It does not replace game-specific validation. A validly shaped request can still be unauthorized or economically abusive.

## Movement tuning and teleports

The module samples server-observed horizontal character displacement. This is a heuristic, not proof: network ownership, physics, slopes, knockback, vehicles, moving platforms, and game mechanics can produce unusual movement. Adjust limits for the experience; use grace windows around server-authorized teleports and movement upgrades:

```lua
ServerGuard.SetMovementLimit(player, 32) -- expected maximum horizontal speed, studs/second
ServerGuard.GrantMovementGrace(player, 2) -- call immediately before/after a trusted teleport
```

Limits are per player and should be set from authoritative game state. `SetMovementLimit` does not set `Humanoid.WalkSpeed`; it configures the monitor's expectation. Exempt movement states (seated, platform-standing, anchored, or in grace) reset the sampling baseline so movement during an exempt interval is not compared against the next sample.

## API

- `Start(options)` starts player tracking and monitoring. Call once from a server `Script`.
- `Stop()` disconnects monitoring, player connections, and guarded remote handlers; it clears per-player limits and grace state. If you start the module again, register protected remotes again after `Start`.
- `ProtectRemoteEvent(remote, key, validator, handler)` returns the `RBXScriptConnection`.
- `SetMovementLimit(player, studsPerSecond)` sets a per-player expected movement cap.
- `GrantMovementGrace(player, durationSeconds?)` suppresses movement checks temporarily.
- `Flag(player, reason, points?)` records a server-originated signal.
- `Flagged` is a server-side `BindableEvent.Event`; listeners receive `(player, reason, score)`.

Options are validated in `Start`; unknown options and invalid values error rather than silently fall back. The default score decays and is for signal aggregation only. No player is kicked or banned by default.

## Security boundaries and references

Roblox's security guidance emphasizes that the server is the authority, every client-triggered action must be validated and rate-limited on the server, and client-side checks are not a security boundary. Server-side detection should aggregate contextual signals and account for false positives. Network ownership affects who simulates physics; use server ownership selectively for critical unanchored assemblies where latency and gameplay permit, not as a blanket setting for every character part.

Official references:

- [Security tactics](https://create.roblox.com/docs/scripting/security/security-tactics)
- [Server-side detection and consequencing](https://create.roblox.com/docs/scripting/security/server-side-detection)
- [Network ownership](https://create.roblox.com/docs/scripting/security/network-ownership)
- [Remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote)

These pages are the primary references for the design principles above. The module is a starting point, not a guarantee against cheating; keep purchases, combat, progression, and other valuable state server-authoritative.
