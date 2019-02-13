All removals are by IItemStack, even if IIngredient is accepted by the corresponding addition!  
Internally, the supplied IItemStack is checked if it matches the recipe, and the recipe is removed if it does.

## Stamper ##

Supports IIngredient for the input. Supports any IIngredient as valid ingredient for <stamp> now.  
`mods.embers.Stamper.add(IItemStack <output>,ILiquidStack <liquid>,IIngredient <stamp>,IIngredient <input>);`  
`mods.embers.Stamper.remove(IItemStack <output>);`  

## Mixer ##

Important thing to note is that there's only 4 inputs on the centrifuge, but JEI only shows 3 inputs.  
`mods.embers.Mixer.add(ILiquidStack <outputfluid>,ILiquidStack [<inputfluid1>,<inputfluid2>,<inputfluid3>,...]);`  
`mods.embers.Mixer.remove(ILiquidStack <outputfluid>);`  

## Melter ##

Supports IIngredient.  
`mods.embers.Melter.add(ILiquidStack <outputfluid>,IIngredient <input>);`  
`mods.embers.Melter.remove(IItemStack <input>);`  
`mods.embers.Melter.remove(ILiquidStack <outputfluid>);`  

## Dawnstone Anvil ##

Supports IIngredient. Bin underneath can catch only one of the outputs!  
`mods.embers.DawnstoneAnvil.add(IItemStack [<output1>,<output2>,...],IIngredient <inputBottom>,IIngredient <inputTop>);`  
`mods.embers.DawnstoneAnvil.remove(IItemStack <inputBottom>,IItemStack <inputTop>);`  
`mods.embers.DawnstoneAnvil.blacklistRepair(IIngredient <input>);`  
`mods.embers.DawnstoneAnvil.blacklistMateriaRepair(IIngredient <input>);`  
`mods.embers.DawnstoneAnvil.blacklistBreakdown(IIngredient <input>);`  

## Exchange Tablet ##

Supports any IIngredient now.  
Supports any Aspect, even custom ones.  
aspect1, aspect2, ... must be String. (ex: `"iron"`)  
range1, range2, ... must be IntRange! (ex: `14 to 64`)  
(Consult CraftTweaker documentation for more information on zenscript types)   
`mods.embers.Alchemy.add(IItemStack <output>,IIngredient [<inputCenter>,<inputSide1>,<inputSide2>,<inputSide3>,<inputSide4>],String:IntRange {<aspect1>:<range1>,<aspect2>:<range2>,...});`  
`mods.embers.Alchemy.remove(IItemStack <output>);`  

## Ember Bore ##



## Utilities ##

`mods.embers.EmberGeneration.addEmberFuel(IIngredient <item>,Double <ember>)`
`mods.embers.EmberGeneration.removeEmberFuel(IItemStack <item>)`
`mods.embers.EmberGeneration.addCatalysisFuel(IIngredient <item>,Double <coefficient>)`
`mods.embers.EmberGeneration.removeCatalysisFuel(IItemStack <item>)`
`mods.embers.EmberGeneration.addCombustionFuel(IIngredient <item>,Double <coefficient>)`
`mods.embers.EmberGeneration.removeCombustionFuel(IItemStack <item>)`
`mods.embers.EmberGeneration.addMetalCoefficient(IIngredient <item>,Double <coefficient>)`
`mods.embers.EmberGeneration.addBoilerFluid(ILiquidStack <fluid>, ILiquidStack <gas>,Double <multiplier>)`
`mods.embers.EmberGeneration.removeBoilerFluid(ILiquidStack <fluid>)`
`mods.embers.EmberGeneration.addSteamEngineFuel(ILiquidStack <fluid>, Double <multiplier>)`
`mods.embers.EmberGeneration.removeSteamEngineFuel(ILiquidStack <fluid>)`