The new version 3.0 is especially needed to restructure the project's packages, previously everything was unified in a single package "me.saiintbrisson.minecraft", and also, everything that was created had to be compatible with previous versions so nothing could be changed if it would not break code compatibility. 

To give you an idea, it has working code from 2016 using the first version of Inventory Framework that works perfectly in the latest version 2.5.4-rc.1.

But things get complicated when it comes to adding features, fixing bugs and so on, so now we have version 3.

* [Relocation](#relocation)
* [Major changes](#major-changes)
* [New State Management System](#new-state-management-system)

## Relocation

Everything that was in the "me.saiintbrisson.minecraft" package has been moved to "me.devnatan.inventoryframework" and subpackages.

An attempt has been made to preserve as many names as possible such as the root View name and context names to make relocation easier.

## Major changes



## New State Management System
The new state handling came to make the data handling experience inside the view more reactive, easy and explicit. 

Previously it was necessary to use a combination of `context.set`, `context.get` and `context.update` together to get and update data and this was a bit strange because the Inventory Framework was not specifically written for this so some things they just didn't work which led to several issues.