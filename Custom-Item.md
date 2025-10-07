## 📖 Creating a Custom Item

This guide will walk you through the basic process of adding a new custom item to your server. We'll use a 'ruby' item as an example.

### 1\. Create and Configure the Item File

First, you need to define your item in a configuration file. If you don't have one, create it in ```plugins/Neko/contents/...```. Then, add the following configuration.

```yml
defaultassets:ruby: # The item's unique key (ID)
  type: item
  properties: # This section defines all the item's behaviors and attributes
    item:
      model: defaultassets:item/ruby # The path to the item's model
```

**Field Explanation:**

  * `defaultassets:ruby`: This is the **unique key** for the item, which prevents conflicts with other items. We recommend using a `namespace:name` format.
  * `type`: Specifies the object's type. In this case, it's an `item`.
  * `properties`: A section for configuring the item's detailed attributes.
  * `model`: Defines the path to the **model file**, which determines the item's in-game appearance (texture).

> [!IMPORTANT]
> Neko does not support auto item/block model generation. Therefore, you need to put model files in ```assets/(namespace)/models/...```

### 2\. Apply the Configuration

After saving your changes to the configuration file, you must apply them to the server. Execute the following command:

```
/neko reload
```

This command reloads the plugin's configuration without needing a full server restart.

### 3\. Get Your Item in-Game

Now that the configuration is loaded, you can join your server and get the item. Use the following command to spawn the item in your inventory:

```
/neko give <player> defaultassets:ruby
```

Simply use the **/neko give** command followed by the **unique key** you defined in Step 1. The item will be added to your inventory.

Congratulations, you've successfully created a custom item\! 🎉