9/2/2025 Tuesday

1123pm
#basic functions for mirror and subdivision

import bpy


def mirror_mod(id):
    
    reflect = obj.modifiers_add(type=id)
    
    reflect.show_on_cage = bool(0)
    reflect.show_in_editmode = bool(1)
    reflect.show_viewport = bool(1)
    reflect.show_render = bool(1)
    
    reflect.use_axis = (bool(1),bool(0),bool(0))
    reflect.use_bisect_axis = (bool(1),bool(0),bool(0))
    reflect.use_clip = True
    

    
def subdivision_mod(id):
    
    more_faces = obj.modifiers_add(type=id)
    
    more_faces.show_on_cage = bool(0)
    more_faces.show_in_editmode = bool(1)
    more_faces.show_viewport = bool(1)
    more_faces.show_render = bool(1)

    key = 1
    more_faces.levels = key
    more_faces.render_levels = key

        
# Iterate over all selected objects
for obj in bpy.context.selected_objects:
    
    if obj.type == 'MESH':  
        
        mod_type = 'MIRROR'
        default = 'yes'
   
        match mod_type:
            
            case 'MIRROR':
                
                if default == 'yes':
                    obj.modifiers_add(type=mod_type)
                else:
                    mirror_mod(mod_type)
                    
            case 'SUBSURF':
                
                if default == 'yes':
                    obj.modifiers_add(type=mod_type)
                else: 
                    subdivision_mod(mod_type):
                        
            case _:
                pass
                 
        bpy.context.view_layer.objects.active = obj
        
    
1125pm
Fail 1. 

Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Moreau", line 201, in <module>
AttributeError: 'Object' object has no attribute 'modifiers_add'. Did you mean: 'modifiers'?

Use this:
obj.modifiers.new(name="Mirror", type='MIRROR')

1127pm
Fail 2

Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Moreau", line 201, in <module>
TypeError: ObjectModifiers.new(): required parameter "name" not specified

Add naming variable

1130pm
Pass 1.
bpy.ops.text.run_script()

Default mode for subdivision mod named subdivv.

1131pm
Fail 3


Found a bug. 

Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Moreau", line 204, in <module>
TypeError: subdivision_mod() missing 1 required positional argument: 'id'

Forgot to update the function call parameters

1132pm
Fail 4.

Another bug.

Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Moreau", line 204, in <module>
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Moreau", line 168, in subdivision_mod
AttributeError: 'Object' object has no attribute 'modifiers_add'. Did you mean: 'modifiers'?

#more_faces = obj.modifiers_add(name=what, type=id)

Changed parameters of functions.

def subdivision_mod(meshy, what):

subdivision_mod(obj, tag)

1137pm
Fail 5. Same bug as last. Forgot to squash it.

1139pm
Pass 2.

Alt mode for subdivision mod named subdivv2. Levels for viewport and render match by design.

#############################################################
1142pm fixed code.

import bpy

def mirror_mod(meshy, what):
    
    reflect = meshy.modifiers.new(name=what, type='MIRROR')
    
    reflect.show_on_cage = bool(0)
    reflect.show_in_editmode = bool(1)
    reflect.show_viewport = bool(1)
    reflect.show_render = bool(1)
    
    reflect.use_axis = (bool(1),bool(0),bool(0))
    reflect.use_bisect_axis = (bool(1),bool(0),bool(0))
    reflect.use_clip = True
    

    
def subdivision_mod(meshy, what):
    
    more_faces = meshy.modifiers.new(name=what, type='SUBSURF')
    
    more_faces.show_on_cage = bool(0)
    more_faces.show_in_editmode = bool(1)
    more_faces.show_viewport = bool(1)
    more_faces.show_render = bool(1)

	#added those two
    more_faces.subdivision_type = 'SIMPLE'
    more_faces.show_only_control_edges = True

    key = 1
    more_faces.levels = key
    more_faces.render_levels = key

        
# Iterate over all selected objects
for obj in bpy.context.selected_objects:
    
    if obj.type == 'MESH':  
        
        #input here
        mod_type = 'SUBSURF'
        tag = 'subdivv2'
        default = 'no'
   
        match mod_type:
            
            case 'MIRROR':
                
                if default == 'yes':
                    obj.modifiers.new(name=tag, type=mod_type)
                else:
                    mirror_mod(obj, tag)
                    
            case 'SUBSURF':
                
                if default == 'yes':
                    obj.modifiers.new(name=tag, type=mod_type)
                else: 
                    subdivision_mod(obj, tag)
                        
            case _:
                pass
                 
        bpy.context.view_layer.objects.active = obj

###########################################################



1151pm
Fail 6. Forgot import bpy.

1152pm
Pass 3.
Subdivision mod added to 5 uv spheres with mirror mods.


1218am 9/3/2025
Will remove mirror modifier setter function. I already did the grunt work. I just have to duplicate and place them. I only needed to automate the subdivision mod additions.

—---------------------------------------------------------------

import bpy


def subdivision_mod(meshy, what):
    
    more_faces = meshy.modifiers.new(name=what, type='SUBSURF')
    
    more_faces.show_on_cage = bool(1)
    more_faces.show_in_editmode = bool(1)
    more_faces.show_viewport = bool(1)
    more_faces.show_render = bool(1)

    #added those two
    more_faces.subdivision_type = 'CATMULL_CLARK'
    more_faces.show_only_control_edges = True

    key = 3
    more_faces.levels = key
    more_faces.render_levels = key

        
# Iterate over all selected objects
for obj in bpy.context.selected_objects:
    
    if obj.type == 'MESH':  
        
        #input here
        mod_type = 'SUBSURF'
        tag = 'subdivide seriously'
        default = 'no'
   
        match mod_type:
             
            case 'SUBSURF':
                
                if default == 'yes':
                    obj.modifiers.new(name=tag, type=mod_type)
                else: 
                    subdivision_mod(obj, tag)
                        
            case _:
                pass
                 
        bpy.context.view_layer.objects.active = obj

    
—------------------------------------------------------------
9/5/25 623am
Add feature to delete mod by name. I intend to add the modifiers again so I can edit the head of Victoria Neuman easily


bpy.ops.object.modifier_remove(modifier="Subdivision.001")

634am

Fail 1. Bug. Forgot to indent in if statement for case 1.

636am
Fail 2. Bug. Invalid syntax  case _:
Improper indentation. Forgot to indent 1


638am

Fail 3. Oversight
Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Neuman", line 331, in <module>
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Neuman", line 292, in remove_mod
AttributeError: 'Object' object has no attribute 'modifier_remove'

652am
Fail 4. Forgot to update function name on function call

653am
Pass 1! Mod labelled subdivision .001 for ears has been removed. Thanks, ChatGPT!

710am
Pass 2. Case 3 works. All mods from mouth section has been deleted

—-------------------------------------------------------
import bpy

def subdivision_mod(meshy, what):
    
    more_faces = meshy.modifiers.new(name=what, type='SUBSURF')
    
    more_faces.show_on_cage = bool(1)
    more_faces.show_in_editmode = bool(1)
    more_faces.show_viewport = bool(1)
    more_faces.show_render = bool(1)

    #added this block
    subdiv_type = 1
   
    match subdiv_type:
            
        case 1:
            more_faces.subdivision_type = 'CATMULL_CLARK'
                
        case 2:
            more_faces.subdivision_type = 'SIMPLE'
            
             
    more_faces.show_only_control_edges = True

    key = 2
    
    more_faces.levels = key
    more_faces.render_levels = key
    
#included this feature    
def remove_exact_mod(unwanted, retrieve):
    unwanted.modifiers.remove(unwanted.modifiers[retrieve])

        
# Iterate over all selected objects
for obj in bpy.context.selected_objects:
    
    """
    option 1 to add mod, 2 for deletion for specific mod, 3 for deletion of all mods
    """
    
    option = 3
    
    match option:
        
        case 1:
            
            if obj.type == 'MESH':  
        
                #input here
                mod_type = 'SUBSURF'
                tag = 'subdivide seriously'
                default = 'no'
   
                match mod_type:
             
                    case 'SUBSURF':
                
                        if default == 'yes':
                            obj.modifiers.new(name=tag, type=mod_type)
                        else: 
                            subdivision_mod(obj, tag)
                    case _:
                        pass
                 
            bpy.context.view_layer.objects.active = obj
            
            
        case 2:
            
            say_name_delete = "Subdivision.001"
            remove_exact_mod(obj, say_name_delete)
            
            #added the clear all mods feature
        case 3:
            
            for wipe in obj.modifiers:
                obj.modifiers.remove(wipe)

        case _:
            pass



—--------------------------------------------------

715am
Did failure test on case 2. Threw this:

Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Neuman", line 343, in <module>
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Neuman", line 303, in remove_exact_mod
KeyError: 'bpy_prop_collection[key]: key "Subdivision.001" not found'

Check to see if mod exists first


Write this
mod_name = "Mirror"  # change this to your modifier name

mod = obj.modifiers.get(mod_name)
if mod:
    obj.modifiers.remove(mod)


725am
The new code works!!!!!!!!!!!!!!!!

get() function is better than for.. in..


729am
Failed, Threw this error

Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Neuman", line 344, in <module>
KeyError: 'bpy_prop_collection[key]: key "Subdivision.001" not found'

732am
Passed. I shouldn’t have omitted the .get function in favor of direct indexing.

738am
This MVP is better now. Not only can it add a modifier, it deletes one or a list of modifiers as well.

1209am 9/6/2025
Added new feature to apply existing modifier

Fail 1.
Python: Traceback (most recent call last):
  File "C:\Users\Home Base\Documents\Animation\Youtuber\The Boys\supe_crashout.blend\Neuman", line 395, in <module>
AttributeError: 'Object' object has no attribute 'modifier_apply'

#dont use
obj.modifier_apply(modifier=tag)

#add this
bpy.ops.object.modifier_apply(modifier=tag)

1215am
Pass 1.
Modifier applied.

1242am
Case 4 won't apply modifiers for more than 1 object.

101am
Needed to add this line bpy.context.view_layer.objects.active = obj to make the object active before applying the modifier.

130am
Decided to add a feature of applying all mods in a batch of objects. The code worked on the first try!!!