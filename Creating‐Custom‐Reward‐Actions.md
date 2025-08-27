# Creating Custom Reward Actions

One of the most powerful features of the Momentum API is the ability to create your own custom reward actions. This allows you to integrate Momentum with other plugins, execute custom game logic, or create unique rewards tailored to your server.

This guide will walk you through creating a custom reward action that displays a title to the player.

## 0. Set up Momentum as a dependency

To do that read [For Developers](https://github.com/thepixel3261/Momentum/wiki/For‐Developers)


## 1. The `RewardActionExecutor` Interface

To create a custom reward action, you need to implement the `RewardActionExecutor` interface. This interface has a single method:

```kotlin
fun execute(ctx: RewardActionContext) {}
```

The `RewardActionContext` provides all the information you need about the event:

*   `ctx.uuid`: The UUID of the player claiming the reward.
*   `ctx.session`: A snapshot of the player's session data.
*   `ctx.params`: A map of the parameters defined for this action in `rewards.yml`.

## 2. Creating the Executor Class

Let's create a class that sends a title to the player. This class will read parameters like the title text, subtitle, and timings from the configuration.

```kotlin
package com.yourplugin.momentumaddon

import de.thepixel3261.momentum.api.MomentumAPI
import de.thepixel3261.momentum.api.RewardActionContext
import de.thepixel3261.momentum.api.RewardActionExecutor
import org.bukkit.Bukkit

class MessageReward : RewardActionExecutor {
    override fun execute(ctx: RewardActionContext) {
        val message = ctx.params["message"] as? String ?: ""
        val player = Bukkit.getPlayer(ctx.uuid) ?: return
        player.sendMessage(message.replace("%player%", player.name))
    }

    companion object {
        fun register() {
            val api = MomentumAPI.get() ?: throw IllegalStateException("MomentumAPI not found!")
            api.rewards().register("message", MessageReward())
        }
    }
}
```

## 3. Registering the Action

Once you have your executor class, you need to register it with Momentum so that it can be used in `rewards.yml`. The best place to do this is in your plugin's `onEnable()` method.

```kotlin
package com.yourplugin.momentumaddon

import com.yourplugin.momentumaddon.rewards.CustomTitleReward
import de.thepixel3261.momentum.api.MomentumAPI
import org.bukkit.plugin.java.JavaPlugin

class YourAddon : JavaPlugin() {
    override fun onEnable() {
        MessageReward.register()
    }
}
```

## 4. Using it in `rewards.yml`

Now you can use your new action type in your `rewards.yml` file:

```yaml
tiers:
  Message Reward:
    id: 100
    unlockAfterMinutes: 120
    materialUnlocked: "NAME_TAG"
    actions:
      - type: message
        message: "Congratulations, %player%!"
        visible: true
        lore:
          - "&7A message."
```

And that's it! You've successfully created and registered a custom reward action. You can use this same pattern to create any kind of reward you can imagine.
