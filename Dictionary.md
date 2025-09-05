

bpy.context.object.modifiers["Subdivision"].show_on_cage = True
bpy.context.object.modifiers["Subdivision"].show_in_editmode = True
bpy.context.object.modifiers["Subdivision"].show_viewport = True
bpy.context.object.modifiers["Subdivision"].show_render = False

#optimal display
bpy.context.object.modifiers["Subdivision.001"].show_only_control_edges = True

#subsurf algorithm selection
bpy.context.object.modifiers["Subdivision"].subdivision_type = 'CATMULL_CLARK'
bpy.context.object.modifiers["Subdivision"].subdivision_type = 'SIMPLE'

#levels
bpy.context.object.modifiers["Subdivision.001"].levels = 2
bpy.context.object.modifiers["Subdivision.001"].render_levels = 2

#delete modifier by name
mod_name = "Mirror"  

mod = obj.modifiers.get(mod_name)
if mod:
    obj.modifiers.remove(mod)

#erase all mods from object(s)
for wipe in obj.modifiers:
    obj.modifiers.remove(wipe)

#add the modifier
obj.modifiers.new(name="Subdivision", type="SUBSURF")