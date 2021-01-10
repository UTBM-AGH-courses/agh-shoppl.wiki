[This report is available here](https://github.com/UTBM-AGH-courses/agh-shoppl/wiki/Home)


# Purpose of the application

This application is etended to save your shopping lists. You can create as many as you want and store each products by categories

# Data structure


<div style="text-align: center">
    <img src="images/class_diagram.png" width="400"/>   
</div>
<div>
    The two main data classes of the application are *ShoppingList* and *Product*. 
    Each shopping list is composed of an hash map by couple a categort (key) and a list of product (value)
</div>

<div style="page-break-after: always;"></div>

# User interface

This application is based on two main activities :

### **MainActivity** : 

This first activity display all created shopping lists

<div style="text-align: center">
    <img src="images/Screenshot_1610280862.png" width="200" />
    <img src="images/Screenshot_1610278752.png" width="200" />
</div>

 

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout>

    <ListView />

    <TextView />

    <Button />

</RelativeLayout>
```

The *ListView* display all the shopping list the user created \
The *TextView* display a message if there are no shopping lists saved yet \
The *Button* display a dialog to create a new shopping list (like shown below)

<div style="text-align: center">
    <img src="images/Screenshot_1610279265.png" width="200" />
</div>

<div style="page-break-after: always;"></div>

### EditShoppingListActivity : 

This second actiity is display when the user press on a shopping list. It display all the products of the shopping list

<div style="text-align: center">
    <img src="images/Screenshot_1610278746.png" width="200" />
</div>

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout>

    <TextView />

    <ExpandableListView />

    <Button />

    <Button />

</RelativeLayout>
```

The *TextView* display the name of the shopping list \
The *ExpandableListView* display the products with their associated category \
The first *Button* saved all the marked products
The second *Button* display a dialog to create a new product (like shown below)

<div style="text-align: center">
    <img src="images/Screenshot_1610281319.png" width="200" />
</div>

<div style="page-break-after: always;"></div>

This activity is also composed of a menu at the top right of the window : 

```xml
<menu>

    <item />

    <item />

</menu>
```

The first *item* display a dialog to edit the name if the shopping list (left screnshot) \
The second *item* display a dialog to confirm the deletion of the shoping list (right screnshot)

<div style="text-align: center">
    <img src="images/Screenshot_1610282234.png" width="200" />
    <img src="images/Screenshot_1610282237.png" width="200" />
</div>

<div style="page-break-after: always;"></div>

# Edit a product

When the user select a product, the same dialog for creating a new one appear but with a new button *DELETE* and with the textfield filled with the product information.

<div style="text-align: center">
    <img src="images/Screenshot_1610284578.png" width="200" />
</div>

<div style="page-break-after: always;"></div>

# Categories management

Each time the user create a new product or edit one and let the field category blank, by default, this category is put into "No category". This category is created by default when a new shopping list is created.

```kotlin
// Get the category from the EditText
val newCategory = dialogBinding.categoryInputText.text.toString()
// If the EditText is empty, replace the category by "No category"
val checkedNewCategory = newCategory.ifEmpty { "No category" }
// Get the previous category of the product (when edited)
val oldCategory = shoppingList.products.keys.toTypedArray()[groupPosition]
// Create a new product with all the information from the different EditText
val product = Product(
    dialogBinding.productNameInputText.text.toString(),
    0,
    dialogBinding.productUnitInputText.text.toString()
)
// Try to cast the quantity into Int. If failed, quantity = 0
val quantity = dialogBinding.productQuantityInputText.text.toString()
try {
    product.quantity = quantity.toInt()
} catch (e: NumberFormatException) {
    product.quantity = 0
}
// If the category did not changed, replace the old product by the new one
if (checkedNewCategory == oldCategory) {
    shoppingList.products[shoppingList.products.keys.toTypedArray()[groupPosition]]?.set(
        childPosition,
        product
    )
// If the category changed
} else {
    // The product is removed from the HashMap
    shoppingList.products[shoppingList.products.keys.toTypedArray()[groupPosition]]?.removeAt(
        childPosition
    )
    // The category is deleted if there is no more product in it
    if (shoppingList.products[shoppingList.products.keys.toTypedArray()[groupPosition]]?.isEmpty() == true) {
        shoppingList.products.remove(shoppingList.products.keys.toTypedArray()[groupPosition])
    }
    // Retreive the list of product of the corresponding category and insert the new product
    val products = shoppingList.products[checkedNewCategory]
    if (products.isNullOrEmpty()) {
        shoppingList.products[checkedNewCategory] = arrayListOf(product)
    } else {
        products.add(product)
    }
}
```
<div style="page-break-after: always;"></div>

## Saving the data

In order to make the data persistent, I chose tu use the SharedMemory android library. Because of we can only save primary types with these library (String, Int, Float, ...), we need to transform our shopping lists before doing anything.

In fact, we have to serialize the data to make them savable.

```kotlin
fun saveShoppingLists(key: String, objArray: ArrayList<Any>) {
    val gson = Gson()
    val objStrings = ArrayList<String>()
    for (obj in objArray) {
        objStrings.add(gson.toJson(obj))
    }
    val myStringList = objStrings.toTypedArray()
    preferences.edit().putString(key, TextUtils.join("‚‗‚", myStringList)).apply()
}
```

In my implementation, I chose to serialize my data into a JSON structure before saving them into the shared preferences.
When every shopping lists are serialized into JSON, I create long string with all of them and by adding `,_,` as separator between each shopping list
## Retrieve the data

When the shopping lists are saved, we have to retrieve them to display them and their products. We have to deserialize the data to make them usable by the application.

```kotlin
fun getShoppingLists(key: String, mClass: Class<*>): ArrayList<Any> {
    val gson = Gson()
    val objStrings = ArrayList(listOf(*TextUtils.split(preferences.getString(key, ""), "‚‗‚")))
    val objects = ArrayList<Any>()
    for (jObjString in objStrings) {
        val value = gson.fromJson(jObjString, mClass)
        objects.add(value)
    }
    return objects
}
```
In a first place, we retreive each shopping list string by cutting the big string stored in the SharedPreferences where there is a separator `,_,`.
When done we just called the method `fromJson` whith the corresponding class (ShoppingList) and the string.