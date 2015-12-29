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
    
        ```YAML
        name: 'say-hello'
        hover:
          action: 'show_text'
          value: '&bClick me to say hello'
        click:
          action: 'run_command'
          value: '/say hello'
        ```
        
        ```YAML
        name: 'hover-info-only'
        hover:
          action: 'show_text'
          value: '&bClicking does nothing'
        ```
* **ItemStack Component**
* **PotionEffect Component**

### Other Components
* **Message Component**
* **List Component**