# Plugin Catalogs

A catalog tells StarScript what can be written in a config file: mechanics, conditions,
targeters, triggers and placeholders with their attributes, and the keys of each kind of YAML
file. StarScript uses it to check drafts on Free and Premium. Premium
[Studio](Web-Editor) uses it for suggestions, the [visual graph](Visual-Graphs) and the
starting points under **New**.

StarScript bundles a catalog for itself, MythicMobs, MythicCrucible and MythicRPG. Any other
plugin supplies its own, and it applies while that plugin is enabled. If you write a plugin
that adds Mythic mechanics or loads its own YAML from Mythic packs, this page is for you.

**MythicEnchants** does this. Its suggestions, file checks and templates come from the
MythicEnchants jar you run, so they always match that version. Update the two together: a
StarScript that no longer bundles the MythicEnchants catalog shows no MythicEnchants
suggestions or templates until MythicEnchants is new enough to supply them.

## Register a catalog

Call one static method from your plugin's `onEnable()`, on the server thread:

```java
com.stelliusstudio.starscript.api.catalog.ExternalCatalogs.register(plugin, json);
```

Add `softdepend: [StarScript]` to your `plugin.yml` so StarScript enables first. Registering
again replaces your catalog, and StarScript removes it when your plugin is disabled.

The methods take only `Plugin` and a `String`, so an optional integration can call them by
reflection and keep no compile-time dependency on StarScript:

```java
Plugin starScript = Bukkit.getPluginManager().getPlugin("StarScript");
if (starScript != null && starScript.isEnabled()) {
    try {
        Class.forName("com.stelliusstudio.starscript.api.catalog.ExternalCatalogs",
                true, starScript.getClass().getClassLoader())
            .getMethod("register", Plugin.class, String.class)
            .invoke(null, this, json);
    } catch (ClassNotFoundException | NoSuchMethodException olderStarScript) {
        // This StarScript predates plugin catalogs.
    } catch (InvocationTargetException rejected) {
        getLogger().warning("StarScript rejected the catalog: " + rejected.getCause().getMessage());
    } catch (IllegalAccessException impossible) {
        throw new IllegalStateException(impossible);
    }
}
```

A rejected document throws `IllegalArgumentException` with a message naming the entry, and
leaves any earlier catalog in place. Every entry is attributed to the registering plugin, so a
plugin can describe only its own content. StarScript refuses a catalog for the four plugins it
bundles data for.

## The document

```json
{
  "schemaVersion": 1,
  "components": [
    {
      "kind": "mechanic",
      "name": "bonusdamage",
      "aliases": ["adddamage", "damagebonus"],
      "description": "Adds a flat amount to the current damage event in place.",
      "parameters": [
        {"name": "amount", "aliases": ["a", "amt"], "type": "double",
         "default": "0", "description": "Flat bonus damage to add."}
      ]
    }
  ],
  "schemas": [
    {
      "context": "enchantment",
      "fields": [
        {"path": "MaxLevel", "type": "int", "values": [], "description": ""},
        {"path": "ValidSlots", "type": "stringlist",
         "values": ["MAINHAND", "OFFHAND", "ARMOR"], "description": ""}
      ]
    }
  ],
  "templates": [
    {
      "id": "enchantment",
      "label": "MythicEnchants · Enchantment",
      "kind": "enchantment",
      "name": "custom:my_enchantment",
      "folder": "Enchantments",
      "description": "A weapon enchantment with an attack skill.",
      "body": "  MaxLevel: 3\n  Skills:\n  - bonusdamage{a=2} @trigger ~onAttack\n"
    }
  ]
}
```

Only `schemaVersion` is required; leave out the sections you do not need.

| Section | What to put in it |
|---------|-------------------|
| `components` | One entry per mechanic, condition, targeter, trigger or placeholder: `kind`, `name`, optional `aliases` and `description`, and `parameters` for the attributes inside `{...}`. `requires` adds "any one of" plugin lists, such as `[["Nexo", "ItemsAdder"]]`. |
| `schemas` | The keys of one kind of YAML file. `context` is the definition type, `path` is the key below the definition name with dots between levels, and `values` lists a fixed set of accepted values. `fileKeys` lists top-level keys that configure the file itself and name no definition, such as `config-version`. |
| `templates` | Starting points for Studio's **New** dialog. |

### Templates

| Field | Meaning |
|-------|---------|
| `id` | Lowercase letters, digits, `_` or `-`. |
| `label` | The name in the template list. |
| `kind` | The definition type of the new file. |
| `name` | The suggested definition name. |
| `description` | One or two sentences shown under the list. |
| `body` | The YAML placed under the definition name, indented two spaces. `{{name}}` is replaced by the name the user enters. |
| `folder` | The pack folder this type belongs in, in your loader's spelling. |
| `namePattern`, `nameHint` | An optional regular expression the name must match, and the explanation shown when it does not. |

New files are created under `MythicMobs/packs` as `Pack/<folder>/<name>.yml`, so templates suit
content your plugin loads from Mythic packs. StarScript decides a file's type from its folder
and name; that detection is built in and already covers enchantments, rarities and reagents.

The document can be up to 8 MiB, with 4096 components, 64 schemas and 64 templates.

## See also

- [Addon API](AddonAPI): register mechanics, conditions, targeters, triggers and placeholders.
- [Editor API](Editor-API): `GET /api/v1/completions/external` returns the supplied catalogs.
- [Web Editor](Web-Editor): where suggestions and templates appear.
