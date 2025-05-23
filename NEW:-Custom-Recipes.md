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

### To integrate your custom resource pack with **[[ResourcePackManager](https://www.spigotmc.org/resources/resourcepackmanager.15990/)](https://www.spigotmc.org/resources/resourcepackmanager.15990/)** (or a similar plugin that manages server-side resource packs), follow these steps:

---

## 🧩 Step-by-Step: Adding to ResourcePackManager

### 1. **Host Your Resource Pack Zip**

Upload your zipped `MyCustomFurnacePack.zip` somewhere accessible via a **direct download link** (HTTP/HTTPS). Options:

* ✅ Dropbox (make sure it’s a *direct* link)
* ✅ GitHub Releases
* ✅ A custom web server
* ✅ Google Drive (with link conversion)

**Example Link Format:**

```
https://example.com/resourcepacks/MyCustomFurnacePack.zip
```

> 🔥 Make sure your file is publicly accessible and doesn’t require login or redirect.

---

### 2. **Configure `config.yml` of ResourcePackManager**

Open the `plugins/ResourcePackManager/config.yml` and add an entry for your new pack.

```yaml
packs:
  mycustomfurnace:
    url: "https://example.com/resourcepacks/MyCustomFurnacePack.zip"
    hash: "sha1_hash_here"
    forced: false
    priority: 10
    permission: "resourcepack.mycustomfurnace"
```

#### What the Fields Mean:

* **url**: Direct download link to the `.zip` file
* **hash**: SHA-1 hash of the zip (used by Minecraft to validate the file)
* **forced**: Set to `true` if you want to *require* users to accept it
* **priority**: Higher number = higher load priority
* **permission**: Optional permission node (e.g., only apply to players with this)

---

### 3. **Generate the SHA-1 Hash**

Minecraft requires a SHA-1 checksum of the `.zip` file. You can generate it with:

#### On Linux/macOS:

```bash
sha1sum MyCustomFurnacePack.zip
```

#### On Windows:

```powershell
Get-FileHash -Path .\MyCustomFurnacePack.zip -Algorithm SHA1
```

Copy the resulting hash into the `hash:` field in the config.

---

### 4. **Give Permissions (Optional)**

If you're using permissions:

* Assign `resourcepack.mycustomfurnace` to the group or players who should get the pack.

---

### 5. **Reload the Plugin**

After updating the config, run:

```
/resourcepack reload
```

Or restart the server.

---

### ✅ Done!

Your users will now be prompted to download and apply the resource pack when they join the server (if `forced: true`), or they can opt in manually.

Would you like me to help generate a sample `config.yml` or the SHA-1 hash of your ZIP if you upload it?
