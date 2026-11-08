# napari-flicker

Blink selected layers in [napari](https://napari.org/) to compare them visually.

https://github.com/user-attachments/assets/845817e9-9fb3-4653-ae04-927c8075b703

## Installation

Install the plugin with pip:

```bash
pip install napari-flicker
```

You can also install it from napari via **Plugins > Install/Uninstall Plugins...**
and searching for `napari-flicker`.

## Usage

Start napari with the plugin:

```bash
napari --with napari-flicker 'Flicker Widget'
```

Or open the widget from the menu: **Plugins > Flicker > Flicker Widget**.

1. Load the layers you want to compare.
2. Tick the layers you want to blink in the **Available Layers** list.
   **Refresh Layers** reloads that list from the viewer, keeping your ticks.
3. Click **Start Flicker**. The selected layers toggle their visibility every
   0.5 seconds, so you can spot differences between them.
4. Click **Stop Flicker** to stop and restore each selected layer to the
   visibility it had when you clicked **Start Flicker**.

## Notes

- **Image**, **Labels**, **Shapes** and **Points** layers can be flickered.
- The flicker interval is fixed at 0.5 seconds.
- All selected layers toggle together.
- The layer list updates automatically when layers are added to or removed
  from the viewer.
- Nothing happens if you start flickering without selecting a layer.
