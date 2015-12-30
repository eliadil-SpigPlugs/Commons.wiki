## Description

Every config file in the `config` subfolder in plugin directory will comply to following rules, described below.  
All configs are written in `YML` format. Nothing changes about syntax per se, but all plugins will refer to this specification for types of values defined in configs.

For example, let's take a simple config. It only has one single node, with key `exampleKey`. It will only accept integer as a valid value. The config description would look like this.

* `exampleKey:` (*Integer Component*)


## Components

All basic componets are listed below. They are separated into few sections. Few of them provide a custom behavior.  
Some plugins might add additional components - description will be provided in appropriate Wiki.


### Simple Components

* **String Component** 
    * Value : String
    * Example :
        * `exampleOne: string value`
        * `exampleTwo: 'String Value with ticks~!'`

* **Integer Component**
    * Value : Integer
    * Example :
        * `exampleOne: 12344234`
        * `exampleTwo: -8765`

* **Double Component**
    * Value : Floating point number
    * Example :
        * `exampleOne: 12344234.234`
        * `exampleTwo: -8765.00`

* **Boolean Component**
    * Value : true or false
    * Example :
        * `exampleOne: true`
        * `exampleTwo: false`
      
      
### Complex Components

* **Button Component**
    * Description : Represents a button used in minecraft chat window - click + hover functionality of tellraw. Additionally, the text values (that are in any way visible to the user) support placeholders, in detail covered HERE.
    * Value :
        * `name:` (*String Component*) - unique id of a button; way to recognize it between other
        * `hover:` (*optional*)
            * `action:` (*String Component*, *optional*)
                * *allowed values* - show_text, show_item, show_achievement
            * `value:` (*String Component* **OR** *ItemStack Component*, *optional*)
                * *required when* - `hover.action` is present
                * *of type ItemStack Component when* - `hover.action` == show_item
                * *of type String Component when* - `hover.action` != show_item
        * `click:` (*optional*)
            * `action:` (*String Component*, *optional*)
                * *allowed values* - open_url, suggest_command, run_command
            * `value:` (*String Component*, *optional*)
                * *required when* - `click.action` is present
    * Example :
    
        ```
        name: 'say-hello'
        hover:
          action: 'show_text'
          value: '&bClick me to say hello'
        click:
          action: 'run_command'
          value: '/say hello'
        ```
        
        ```
        name: 'hover-info-only'
        hover:
          action: 'show_text'
          value: '&bClicking does nothing'
        ```
        
* **ItemStack Component**
    * Description : Represents an item stack that can be created and given to a player. Or used in some other way. 
    * Value :
        * `name:` (*String Component*) - item/block name
                * *allowed values* - all minecraft block/item names, without the minecraft: part. Refer to http://minecraft.gamepedia.com/Data_values/Block_IDs
        * `count:` (*Integer Component*, *optional*) - how many items in a stack. Defaults to 1 if not provided.
        * `damage:` (*Integer Component*, *optional*) - the damage value of the item (eg. wool colors). Defaults to 0.
        * `nbt:` (*String Component*, *optional*) - a name of a file from `nbt` subfolder that will represent tag values of this itemstack.
    * Example :
    
        ```
        name: 'sugar'
        count: 20
        damage: 0
        nbt: 'sugar-fuel-icon'
        ```
        
        ```
        name: 'packed_ice'
        count: 64
        damage: 0
        ```
        
        ```
        name: 'furnace'
        count: 64
        ```
        
* **PotionEffect Component**
    * Description : Represents a potion effect that can be used in various custom scenarios - eg. if a plugin would like to buff player on killing villagers, it would use this component to make the buff cofigurable.
    * Value :
        * `name:` (*String Component*) - status effect name
                * *allowed values* - all minecraft status effect names, without the minecraft: part. Refer to http://minecraft.gamepedia.com/Data_values#Status_effects
        * `duration:` (*Integer Component*) - duration of the effect, in ticks
        * `amplifier:` (*Integer Component*) - amplifier of effect
        * `ambient:` (*Boolean Component*) - whether or not it should produce more translucent particles
        * `particles:` (*Boolean Component*) - whether it has particles or not
    * Example :
    
        ```
        name: 'haste'
        duration: 200
        amplifier: 10
        ambient: 'false'
        particles: 'true'
        ```
        
        
### Other Components

* **Message Component**
    * Description : This component is a specialized verion of String Component. Mostly used for messages sent to players or console. It will colorize the message.
      It can contain placeholders, that will be replaced with proper value before message is sent, for example :  
      ```YAML
      someKey: 'I am a message with placeholder! Hi, ${PLAYER_NAME}'
      ```
      
      It can also contain buttons - click + hover functionality from tellraw command. The buttons are specified using Button Components (explained above). Can be referenced like that :
      ```YAML
      someOtherKey: `I am a message with Button! %{Button Text|say-hello}
      ``` 
      
      Every Message Component should come with list of placeholder it support, in square brackets :
      
      * `exampleKey:` (*Message Component*) [*PLAYER_NAME*]
      
      More detailed description for buttons and placeholders (with some pictures) can be found HERE.
    * Value : String
    * Example :
    
        ```
        messageOne: '&cColorful Messages!'
        ```
        
        ```
        messageOne: '&cColorful Messages!&kCrazy Formatting &r&cAnd back to normal.'
        ```
        
        ```
        messageOne: 'Hello, &6${PLAYER_NAME}! Welcome to our server. Click %{HERE|help-button} to read help.' 
        ```
        
* **List Component**
    * Description : In some cases, more than one component is required. For example, if plugin required a list of potion effects to apply on some action.  
      List can contain many elements of the same type. It can also contain just one element - in this case, you can (but don't have to) put it not as a list, but as a single element.
    * Value: List of *Any Component*
    * Example :
    
        ```YAML
        listOfMessages: 
          - 'Hi, ${PLAYER_NAME}!'
          - 'Welcome to our server.'
          - 'Please read through our %{&n&3rules|rules-button}.
        ```
        
        ```
        listWithOnlyOneCanLookLikeThis: 'I am just a one message, no need to split me into a list~!'
        ```
        
        ```
        listOfInts: [1,1,2,3,5,8,13] 
        ```
        
        ```
        listOfComplex: 
        - 
          name: 'haste'
          duration: 200
          amplifier: 10
          ambient: 'false'
          particles: 'true'
        - 
          name: 'speed'
          duration: 200
          amplifier: 10
          ambient: 'false'
          particles: 'true'
        ```
        
        