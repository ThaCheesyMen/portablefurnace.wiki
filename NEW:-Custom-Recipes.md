<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's a cleanly formatted version of your message, suitable for a GitHub README or wiki page. I've used Markdown conventions for structure, code formatting, and emphasis:</p>
<hr>
<h1>Custom Resource Pack Guide for Portable Furnace Plugin</h1>
<h2>Prerequisites</h2>
<p>Before you begin, ensure the following:</p>
<ul>
<li>
<p>✅ You have the <strong>modified version of the Portable Furnace plugin</strong> installed on your server.</p>
</li>
<li>
<p>✅ You have a <strong>basic understanding</strong> of how to install and enable resource packs in Minecraft.</p>
</li>
<li>
<p>✅ You have access to <strong>image editing software</strong> for creating texture files (<code inline="">.png</code>).</p>
</li>
<li>
<p>✅ You have a <strong>text editor</strong> for editing <code inline="">.json</code> configuration files.</p>
</li>
</ul>
<hr>
<h2>Step-by-Step Guide</h2>
<h3>1. Create the Resource Pack Folder Structure</h3>
<p>Start by creating a folder for your resource pack. Inside this folder, create the standard Minecraft resource pack structure:</p>
<pre><code>MyCustomFurnacePack/
├── assets/
│   └── minecraft/
│       ├── models/
│       │   └── item/
│       └── textures/
│           └── item/
└── pack.mcmeta
</code></pre>
<hr>
<h3>2. Create the <code inline="">pack.mcmeta</code> File</h3>
<p>This file tells Minecraft about your resource pack. Example:</p>
<pre><code class="language-json">{
  "pack": {
    "pack_format": 26,
    "description": "Custom Furnace GUI Pack"
  }
}
</code></pre>
<blockquote>
<p>🔍 Adjust <code inline="">pack_format</code> based on your Minecraft version. <a href="https://minecraft.wiki/w/Resource_Pack#pack_format">Check the correct value here</a>.</p>
</blockquote>
<hr>
<h3>3. Identify Base Items and <code inline="">CustomModelData</code></h3>
<p>The plugin uses standard Minecraft items with <code inline="">CustomModelData</code> to render the GUI. Example mappings:</p>

GUI Element | Base Item | CustomModelData
-- | -- | --
Background | BLACK_STAINED_GLASS_PANE | 1001
Progress (0%) | STONE | 2001
Progress (<33%) | STONE | 2002
... | ... | ...


<blockquote>
<p>🔧 These values <strong>must match</strong> the ones in the plugin’s <code inline="">config.yml</code>.</p>
</blockquote>
<hr>
<h3>4. Create/Modify Base Item Model Files</h3>
<p>Tell Minecraft to use different models for items with specific <code inline="">CustomModelData</code>.</p>
<p><strong>File: <code inline="">black_stained_glass_pane.json</code></strong></p>
<pre><code class="language-json">{
  "parent": "item/generated",
  "textures": {
    "layer0": "minecraft:item/black_stained_glass_pane"
  },
  "overrides": [
    {
      "predicate": { "custom_model_data": 1001 },
      "model": "minecraft:item/custom_furnace_background"
    }
  ]
}
</code></pre>
<p><strong>File: <code inline="">stone.json</code></strong></p>
<pre><code class="language-json">{
  "parent": "block/cube_all",
  "textures": {
    "all": "minecraft:block/stone"
  },
  "overrides": [
    {
      "predicate": { "custom_model_data": 2001 },
      "model": "minecraft:item/custom_furnace_progress_0"
    }
  ]
}
</code></pre>
<blockquote>
<p>📝 Add to existing files if you're merging multiple packs.</p>
</blockquote>
<hr>
<h3>5. Create Custom Model Files</h3>
<p>For each custom model, create a <code inline="">.json</code> file pointing to the correct texture.</p>
<p><strong>Example: <code inline="">custom_furnace_background.json</code></strong></p>
<pre><code class="language-json">{
  "parent": "item/generated",
  "textures": {
    "layer0": "minecraft:item/custom_furnace_background_texture"
  }
}
</code></pre>
<p>Repeat this step for each progress and fuel state (e.g., <code inline="">custom_furnace_progress_0.json</code>, <code inline="">custom_furnace_fuel_empty.json</code>, etc.).</p>
<hr>
<h3>6. Create Texture Files</h3>
<p>Place your <code inline="">.png</code> textures in the correct path:</p>
<pre><code>assets/minecraft/textures/item/
</code></pre>
<p>Examples:</p>
<ul>
<li>
<p><code inline="">custom_furnace_background_texture.png</code></p>
</li>
<li>
<p><code inline="">custom_furnace_progress_0_texture.png</code></p>
</li>
</ul>
<blockquote>
<p>🎨 Make sure these are standard PNG files.</p>
</blockquote>
<hr>
<h3>7. Configure the Plugin (<code inline="">config.yml</code>)</h3>
<p>Edit the plugin config located at:</p>
<pre><code>plugins/PortableFurnace/config.yml
</code></pre>
<p>Under <code inline="">gui.custom-textures</code>, add entries like:</p>
<pre><code class="language-yaml">gui:
  custom-textures:
    background: 1001
    progress:
      "0": 2001
      "33": 2002
      ...
</code></pre>
<blockquote>
<p>✅ Save and <strong>reload or restart</strong> the plugin after making changes.</p>
</blockquote>
<hr>
<h3>8. Install and Enable the Resource Pack</h3>
<ol>
<li>
<p>Zip the contents of <code inline="">MyCustomFurnacePack</code> (make sure <code inline="">assets/</code> and <code inline="">pack.mcmeta</code> are at the root).</p>
</li>
<li>
<p>Place the <code inline="">.zip</code> file into your Minecraft client's <code inline="">resourcepacks/</code> folder.</p>
</li>
<li>
<p>In Minecraft:</p>
<ul>
<li>
<p>Go to <strong>Options → Resource Packs</strong></p>
</li>
<li>
<p>Move your custom pack to the <strong>Selected</strong> list.</p>
</li>
<li>
<p>Click <strong>Done</strong> to apply.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Troubleshooting</h2>
<p>If your textures don't show:</p>
<ul>
<li>
<p>🔎 Double-check file paths and names.</p>
</li>
<li>
<p>✅ Validate <code inline="">.json</code> syntax.</p>
</li>
<li>
<p>🔄 Confirm <code inline="">CustomModelData</code> values match between resource pack and config.</p>
</li>
<li>
<p>✔️ Ensure the resource pack is properly applied in Minecraft.</p>
</li>
</ul>
<hr>
<p>Let me know if you'd like this exported to a <code inline="">README.md</code> file or need a ZIP template to get started.</p></body></html><!--EndFragment-->
</body>
</html>Here's a cleanly formatted version of your message, suitable for a GitHub README or wiki page. I've used Markdown conventions for structure, code formatting, and emphasis:

---

# Custom Resource Pack Guide for Portable Furnace Plugin

## Prerequisites

Before you begin, ensure the following:

* ✅ You have the **modified version of the Portable Furnace plugin** installed on your server.
* ✅ You have a **basic understanding** of how to install and enable resource packs in Minecraft.
* ✅ You have access to **image editing software** for creating texture files (`.png`).
* ✅ You have a **text editor** for editing `.json` configuration files.

---

## Step-by-Step Guide

### 1. Create the Resource Pack Folder Structure

Start by creating a folder for your resource pack. Inside this folder, create the standard Minecraft resource pack structure:

```
MyCustomFurnacePack/
├── assets/
│   └── minecraft/
│       ├── models/
│       │   └── item/
│       └── textures/
│           └── item/
└── pack.mcmeta
```

---

### 2. Create the `pack.mcmeta` File

This file tells Minecraft about your resource pack. Example:

```json
{
  "pack": {
    "pack_format": 26,
    "description": "Custom Furnace GUI Pack"
  }
}
```

> 🔍 Adjust `pack_format` based on your Minecraft version. [[Check the correct value here](https://minecraft.wiki/w/Resource_Pack#pack_format)](https://minecraft.wiki/w/Resource_Pack#pack_format).

---

### 3. Identify Base Items and `CustomModelData`

The plugin uses standard Minecraft items with `CustomModelData` to render the GUI. Example mappings:

| GUI Element     | Base Item                  | CustomModelData |
| --------------- | -------------------------- | --------------- |
| Background      | `BLACK_STAINED_GLASS_PANE` | `1001`          |
| Progress (0%)   | `STONE`                    | `2001`          |
| Progress (<33%) | `STONE`                    | `2002`          |
| ...             | ...                        | ...             |

> 🔧 These values **must match** the ones in the plugin’s `config.yml`.

---

### 4. Create/Modify Base Item Model Files

Tell Minecraft to use different models for items with specific `CustomModelData`.

**File: `black_stained_glass_pane.json`**

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "minecraft:item/black_stained_glass_pane"
  },
  "overrides": [
    {
      "predicate": { "custom_model_data": 1001 },
      "model": "minecraft:item/custom_furnace_background"
    }
  ]
}
```

**File: `stone.json`**

```json
{
  "parent": "block/cube_all",
  "textures": {
    "all": "minecraft:block/stone"
  },
  "overrides": [
    {
      "predicate": { "custom_model_data": 2001 },
      "model": "minecraft:item/custom_furnace_progress_0"
    }
  ]
}
```

> 📝 Add to existing files if you're merging multiple packs.

---

### 5. Create Custom Model Files

For each custom model, create a `.json` file pointing to the correct texture.

**Example: `custom_furnace_background.json`**

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "minecraft:item/custom_furnace_background_texture"
  }
}
```

Repeat this step for each progress and fuel state (e.g., `custom_furnace_progress_0.json`, `custom_furnace_fuel_empty.json`, etc.).

---

### 6. Create Texture Files

Place your `.png` textures in the correct path:

```
assets/minecraft/textures/item/
```

Examples:

* `custom_furnace_background_texture.png`
* `custom_furnace_progress_0_texture.png`

> 🎨 Make sure these are standard PNG files.

---

### 7. Configure the Plugin (`config.yml`)

Edit the plugin config located at:

```
plugins/PortableFurnace/config.yml
```

Under `gui.custom-textures`, add entries like:

```yaml
gui:
  custom-textures:
    background: 1001
    progress:
      "0": 2001
      "33": 2002
      ...
```

> ✅ Save and **reload or restart** the plugin after making changes.

---

### 8. Install and Enable the Resource Pack

1. Zip the contents of `MyCustomFurnacePack` (make sure `assets/` and `pack.mcmeta` are at the root).
2. Place the `.zip` file into your Minecraft client's `resourcepacks/` folder.
3. In Minecraft:

   * Go to **Options → Resource Packs**
   * Move your custom pack to the **Selected** list.
   * Click **Done** to apply.

---

## Troubleshooting

If your textures don't show:

* 🔎 Double-check file paths and names.
* ✅ Validate `.json` syntax.
* 🔄 Confirm `CustomModelData` values match between resource pack and config.
* ✔️ Ensure the resource pack is properly applied in Minecraft.

