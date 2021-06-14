= Information
Everything in this plugin is configurable editing the config.yml file. Here you can find help to do it.
== config.yml

=== General configuration
Configurate the prefix that will replace %prefix% placeholder.
prefix: '&a&l[&6&lChatBot&a&l]'

Select the language yml you want to use. By default, you can use 'en'(english) or 'es'(spanish). You can modify them as you want or create a new file using the name language-(your language).yml and setting this language here. For example, if you want to add a russian language file, you can create a new YAML file named language-ru.yml and set 'ru' here. Remember to keep the keys of the language file, only edit the messages.
language: en

This is the time (inactive seconds) to wait before abandoning the configuration conversation.
time-out: 360

Time (in milliseconds) before the bot responses a message.
delay: 20

Time (in seconds) before the bot responses to the same player.
player-cooldown: 5

Here you can config what words do you want to be used while the player is configurating messages.
cancel-word: "cancel"
done-word: "done"
yes-word: "yes"
no-word: "no"

Here you can edit all the menus as you want, setting title, items, names, lores, etc.
main-menu:
  title: '&8ChatBot menu'
  items:
    keys:
      material: PAPER
      name: '&bOpen %key%'
      lore:
        - '&7Right click to open key menu'
    create:
      material: EMERALD_BLOCK
      name: '&bAdd a new key'
      lore:
        - '&7Right click to add a new key'
    next-page:
      material: ARROW
      name: '&bGo to page %next_page%'
      lore:
        - '&bClick here to go to next page'
    previous-page:
      material: ARROW
      name: '&bGo to page %previous_page%'
      lore:
        - '&bClick here to go to previous page'
key-menu:
  title: '&8Seeing %key%'
  items:
    messages:
      material: WRITTEN_BOOK
      name: '&bSee or edit messages'
      lore:
        - '&7Click here to go to menu'
    permission-responses:
      material: EMERALD_BLOCK
      name: '&bSee or edit permission responses'
      lore:
        - '&7Click here to go to menu'
    no-permission-responses:
      material: REDSTONE_BLOCK
      name: '&bSee or edit no-permission responses'
      lore:
        - '&7Click here to go to menu'
    add-message:
      material: EMERALD_BLOCK
      name: '&bAdd message'
      lore:
        - '&7Click here to add a message'
    permission:
      material: PAPER
      name: '&b%permission%'
      lore:
        - '&7Click here to edit permission'
    remove-key:
      material: BARRIER
      name: '&bRemove key'
      lore:
        - '&7Click here to remove key'
    back:
      material: ARROW
      name: '&bBack to Main Menu'
      lore:
        - '&7Click here to go back'
remove-menu:
  title: '&8Remove %key%'
  items:
    confirm:
      material: EMERALD_BLOCK
      name: '&bConfirm remove of %key%'
      lore:
        - '&7Click here to confirm remove'
    cancel:
      material: REDSTONE_BLOCK
      name: '&bCancel remove of %key%'
      lore:
        - '&7Click here to cancel remove'
permission-menu:
  title: '&8Permission options for key &d%key%'
  items:
    create:
      material: EMERALD_BLOCK
      name: '&bEdit permission %permission%'
      lore:
        - '&7Click here to start'
    see:
      material: REDSTONE_BLOCK
      name: '&bSee or remove permission'
      lore:
        - '&7Click here to see'
    back:
      material: ARROW
      name: '&bBack to Main Menu'
      lore:
        - '&7Click here to go back'
messages-menu:
  title: '&8Messages options for key &d%key%'
  items:
    create:
      material: EMERALD_BLOCK
      name: '&bAdd a new message'
      lore:
        - '&7Click here to start'
    see:
      material: REDSTONE_BLOCK
      name: '&bSee all messages'
      lore:
        - '&7Click here to see'
    back:
      material: ARROW
      name: '&bBack to Main Menu'
      lore:
        - '&7Click here to go back'
permission-responses-menu:
  title: '&8Permission responses options for key &d%key%'
  items:
    create:
      material: EMERALD_BLOCK
      name: '&bAdd a new permission response'
      lore:
        - '&7Click here to start'
    see:
      material: REDSTONE_BLOCK
      name: '&bSee all permission responses'
      lore:
        - '&7Click here to see'
    back:
      material: ARROW
      name: '&bBack to Main Menu'
      lore:
        - '&7Click here to go back'
no-permission-responses-menu:
  title: '&8No permission responses options for key &d%key%'
  items:
    create:
      material: EMERALD_BLOCK
      name: '&bAdd a new no permission response'
      lore:
        - '&7Click here to start'
    see:
      material: REDSTONE_BLOCK
      name: '&bSee all no permission responses'
      lore:
        - '&7Click here to see'
    back:
      material: ARROW
      name: '&bBack to Main Menu'
      lore:
        - '&7Click here to go back'