# Create your own survival tab

This tutorial will help you create a new tab to the survival inventory.
This tutorial will not learn you how to create a mod. You need to already have setup a modding workspace.

## Adding Tabs4Survival as dependency
The easiest way to add Tabs4Survival in your workspace is to use the curseforge maven repository. 
First you need to add the curseforge repository in your build.gradle. Above dependencies, add :
```gradle
repositories {
    maven {
        name = "CurseForge"
        url = "https://minecraft.curseforge.com/api/maven/"
    }
}
```
Next you need to add the dependency itself. In dependencies, add `compile fg.deobf("tabs4survival:tabs4survival:MC_VERSION:MOD_VERSION")` (replace `MC_VERSION` by the last version avaible on [curseforge page](https://www.curseforge.com/minecraft/mc-mods/tabs4survival) and `MC_VERSION` by your minecraft version). The dependencies block should look something like that :
```gradle
dependencies {
    minecraft 'net.minecraftforge:forge:1.14.4-28.0.100'
    compile fg.deobf("tabs4survival:tabs4survival:1.14.4:1.0.0")
}
```
You need to refresh your gradle project. Otherwise change you make will not be apply.

## Add a new survival tab

To create a survival tab you need to have a working screen like every other gui. 
Then create a new class that will extends `SurvivalTab` (from package `ml.denis3d.tabs4survival`) and add a constructor. You need to pass to the super constructor your gui width and height. You need to call two more methods in the constructor : `setRegistryName` who require a resource location like for block and `setRenderStack` who require an ItemStack that will be display as your tab icon. Your class will look like that
```Java
public class TutorialTab extends SurvivalTab {
    public TutorialTab() {
        super(176, 166);
        setRegistryName(new ResourceLocation("modid", "unique_name"));
        setRenderStack(new ItemStack(Items.DIAMOND));
    }
}
```

You need to override one more method : `getGui`. You just need to return your gui : 
```Java
    @Override
    public Class<? extends Screen> getGui() {
        return TestScreen.class;
    }
```

If your gui constructor take parameters, you can in addition of `getGui` override onPress methode and put the code to open your gui (aka : `Minecraft.getInstance().displayGuiScreen(new myScreen(some, parameters));`)

Here what the your class should like at the end : 
```Java
public class TutorialTab extends SurvivalTab {
    public TutorialTab() {
        super(176, 166);
        setRegistryName(new ResourceLocation("modid", "unique_name"));
        setRenderStack(new ItemStack(Items.DIAMOND));
    }

    @Override
    public Class<? extends Screen> getGui() {
        return TestScreen.class;
    }

    //Optional
    @Override
    public void onPress() {
        Minecraft.getInstance().displayGuiScreen(new TestScreen(Minecraft.getInstance().player));
    }
}
```

## Register your tab

To register your tab, just subscribe to the RegistryEvent.Register<SurvivalTab> and register your tab(s).
/!\ RegistryEvent is from MOD event bus.

```Java
@Mod.EventBusSubscriber(bus=Mod.EventBusSubscriber.Bus.MOD)
public static class RegistryEvents {
    @SubscribeEvent
    public static void onTabsRegistry(final RegistryEvent.Register<SurvivalTab> tabRegistryEvent) {
        blockRegistryEvent.getRegistry().register(new TutorialTab());
    }
}
```

## Add Tabs4Survival as a required dependenciy

Add this code at the end of your `mods.toml` file (in resources/META-INF folder). Just replace YOUR_MODID by your modid.
```TOML
[[dependencies.YOUR_MODID]]
    modId="tabs4survival"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="BOTH"
```

## Result :
![Result](https://user-images.githubusercontent.com/35769613/64910573-b30d8600-d70f-11e9-8c8d-4e37c43127e2.PNG)

## Misc
**Can I repack this mod in my own mod ?**
     No, you can't repack this mod inside your one because downloading the mod on this page is the only way I have to be rewarded for my work. You can uplaod a mod who use Tabs4Survival in curseforge but you need to add it as dependency. You can still contact me if you want to discute about that.