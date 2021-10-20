# [Plugins](https://github.com/cs-discord-at-ucf/lion/blob/master/src/common/plugin.ts)

## Properties of a plugin

### commandName

The default name of the plugin that is called by the user (ie: `!register ...`)

### name

The pretty name of a plugin for logging purposes usually (ie: `Register Plugin`)

### description

Tells what a plugin does, this is displayed when the help plugin is called

### usage

A sample string of how to use a plugin (ie: `!register <class_1> <class_2> <class_n>`)
The exclamation point is implied, and added automatically at runtime of the help plugin
If multiple usages examples is necessary, add a `\n` to separate each example. The help plugin will add the `!` to each line.

### permission

A [ChannelType]() that states what type of channels this plugin is allowed in

### minRoleToRun

Optional field. It takes a [RoleType] and checks to see if the caller of the plugin has sufficient permissions to call this plugin.

### pluginAlias

An array of strings that server as alternate names for a plugin. (ie: `!market list` and `!marketplace list` do the same thing)

### pluginChannelName

Optional Field. If this is specified using one of the channels in the [Constants](https://github.com/cs-discord-at-ucf/lion/blob/b7ed70745146851867d1c572d779cbf260d48f02/src/common/constants.ts#L17-L95), when specified a plugin will only run in this specified channel.

### commandPattern

Optional Field. If specified, it tests the arguments given to the [validate function](https://github.com/cs-discord-at-ucf/lion/blob/b7ed70745146851867d1c572d779cbf260d48f02/src/common/plugin.ts#L35) and if they dont match the plugin does not run.

### isActive

A feature flag that allows admins to dynamically turn on and off plugins through the [controller plugin](https://github.com/cs-discord-at-ucf/lion/blob/master/src/app/plugins/controller.plugin.ts)