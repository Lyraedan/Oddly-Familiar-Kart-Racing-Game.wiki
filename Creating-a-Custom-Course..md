## BEFORE GETTING STARTED
* Follow the setup instructions located on the project readme.
* Make sure you have the correct version of Unity installed (this can be found on the project readme).
* It is expected you know how the basics of how Unity works (Making scenes, setting up materials, importing models etc)

# I am in the process of streamlining the level creation progress so use an existing map as your template (for now) This page will get updated as time goes on

---

## How They Work
Courses are split into **two variants**: `"scene"` and `"assets"`.

> **Important:** Your scene file must be in the `"scene"` variant, and all assets (models, textures, prefabs, etc.) must be in `"assets"`.

> **The names must exactly match** `"scene"` and `"assets"`; otherwise, it will not work.

To see what bundle and variant an asset is associated with, select it in the **Project** window and look at the **Inspector**:

<img width="470" height="936" alt="image" src="https://github.com/user-attachments/assets/c88e9366-5433-4683-8ce4-9719bce93fdc" />

At the very bottom of the Inspector, you'll see **Asset Labels**.  
The structure is:  

**`'bundle name' 'variant'`**

<img width="461" height="81" alt="image" src="https://github.com/user-attachments/assets/111191d2-3a25-4704-8724-166cd5293398" />

> Course bundles **must start with** `"course_"`.

---

### Setting Up Bundles and Variants

1. Click the **Bundle** field (it may say `"None"`) and select **New…**.  
   Enter a bundle name, e.g., `"course_mycoolmap"`.

2. Click the **Variant** field (it may also say `"None"`) and select **New…**.  
   Enter the variants: `"scene"` and `"assets"` (these must match exactly).

3. For your scene file:
   * Set the **Variant** to `"scene"`.
   * Set the **Bundle Name** to the bundle you just created.

4. For organization:
   * Create a new folder called `"<MapName>Assets"`.
   * Set its **Bundle Name** to the new bundle.
   * Set its **Variant** to `"assets"`.  
     > This folder will hold your map models, materials, textures, etc.  
     > Even though the folder has the `"assets"` variant, you still need to assign the variant to each file manually.

### Example Folder Structure
* MyCoolSceneAssets/

  * Map Model.fbx

  * Map Textures.png

  * Map Materials.mat

    ...

* MyCoolScene.unity

5. Select your assets (CTRL + CLICK or SHIFT + CLICK) and assign them to the new bundle, setting their **Variant** to `"assets"`.

**Example:** Coconut Mall model

<img width="461" height="184" alt="image" src="https://github.com/user-attachments/assets/93c08467-209a-44fd-a580-62641a678148" />

---

> You are now ready to make your level.  
> **Note:** Custom scripts do **not** work in asset bundles.

---

## How to make a Scene
Its recommended you duplicate an existing example map (Like Water Park or Mario Circuit) as those are configured.

Water Part has both Gliders and Propellers and Water configured but Mario Circuit has AI but lacks the Propellers and Water
> In the future after the codebase has been refactored this won't be a requirement

---

## Importing custom models
You can just drag the models from your file explorer into the project window and Unity will import them

---

## How to Build

At the top of the Unity Editor, you will see **Mod Tools**. The available options are:

* **Build All Assets** – Builds all `.assets` bundles.  
* **Build All Scenes** – Builds all `.scene` bundles.  
* **Build All UGC** – Builds `.assets` and `.scene` for all bundles.  
* **Build Map (Scene + Assets)** – Builds `.assets` and `.scene` for a specific map.  
* **Build Specific Bundle** – Builds an individual bundle.

If your map is ready, click **Build Map**.  
If `.assets` and `.scene` are set up correctly, it will build them to: `Mods/Courses`
> If a build fails, an error or warning will appear in the console.

Finally load up the game and once the maps are loaded in they'll appear in the course selection menu

---

## Sharing your Map!

After building in Unity's base directory (Where `Assets` is) You'll see a `Mods` folder inside `Mods/Courses` you will see 4 new files.

The 2 scene and assets bundles but also 2 manifest files.

Simply package those up and send them to your friends.
> In the future Mod.IO will be integrated into Release builds and a `Upload Mod` will be added to the `Mod Tools` and you'll be able to do it straight from Unity and people will be able to view / download them straight from the game