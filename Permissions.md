```yaml
permissions:
  crazybosses.admin:
    description: Gives access to all admin commands
    default: op
    children:
      crazybosses.reload: true
      crazybosses.creator: true
      crazybosses.arena: true
      crazybosses.spawn: true
      crazybosses.egg: true
      crazybosses.killall: true
      crazybosses.egg.use: true
  crazybosses.reload:
    description: Gives access to reload the plugin
    default: op
  crazybosses.creator:
    description: Gives access to the Creator GUI and the create/edit/delete/list commands
    default: op
  crazybosses.arena:
    description: Gives access to the arena creator and the arena wand
    default: op
  crazybosses.spawn:
    description: Gives access to spawning bosses through the command
    default: op
  crazybosses.egg:
    description: Gives access to giving boss eggs
    default: op
  crazybosses.killall:
    description: Gives access to removing active bosses
    default: op
  crazybosses.egg.use:
    description: Allows players to use boss eggs
    default: true
```