## Project queries

### Find all textures bigger than 4K
`p: t=Texture width>=<$number:4096,64,8192$>`

![query](query-examples/in_project_texture_4096.png)

### Find all Materials using X shader
`p: t=Material shader=Assets/Personal/ElliottC/Shaders/PBR_StandardSand.shadergraph`

![query](query-examples/in_project_material_shader.png)

### Find all Materials using X Texture
`p: t=Material ref=Assets/Personal/Bondhan/Shaders/3DNoise_T.psd`

![query](query-examples/in_project_material_ref.png)

### Find all my scenes
`p: t=SceneAsset`

![query](query-examples/in_project_scenes.png)

### Find assets with tags having X
`p: tag=MainCamera`

![query](query-examples/in_project_tag_camera.png)

### Find all Assets referencing a specific prefab
`p: ref="Assets/Prefabs/Crystal.prefab"`

![query](query-examples/prefabs_usage.png)

### Find all Scenes using specific prefab
`p: t:scene ref="Assets/Prefabs/Crystal.prefab"`

![query](query-examples/in_project_scene_ref.png)

### Show me all prefab variants
`p: prefab:variant`

![query](query-examples/in_project_scene_ref.png)

### Show me all assets used in selected prefab
`p: ref=”Assets/LEGO/Prefabs/LEGO Models/Buildings/Fence.prefab”`

![query](query-examples/in_project_reference_fence.png)

### [Find all scene objects with missing scripts](https://github.com/Unity-Technologies/com.unity.search.extensions/pull/9)
`p: missing:scripts scene="Assets/Scenes/Test/SampleScene.unity"`

![query](query-examples/in_project_missing_scripts.png)

### [Find all prefab objects with missing scripts](https://github.com/Unity-Technologies/com.unity.search.extensions/pull/9)
`p: missing:scripts from=prefab`

![query](query-examples/in_project_missing_scripts_from_prefab.png)

## Scene Queries

### Find all mesh in scene bigger than X poly/vertices
`h: t=MeshFilter vertices>4096`

![query](query-examples/in_hierarchy_mesh_filter_vertices.png)

`h: t=MeshFilter faces>1024`

![query](query-examples/in_hierarchy_mesh_filter_faces.png)


### Find all Renderers using X Material
`h: t=MeshRenderer ref="Assets/Art/Environment/Materials/Architect/M_Metal01.mat"`

![query](query-examples/in_hierarchy_mesh_renderer_ref.png)

### Find all Cameras with X set to X
`h: t:Camera #fieldofview>70`

![query](query-examples/in_hierarchy_camera_fieldofview.png)

### Find objects on a layer having properties
`h: t:Light #m_layer=5 #m_Intensity>0.5`

![query](query-examples/in_hierarchy_layer_light.png)

### Find all mesh renderers in scene where contribute to GI = true
`h: t:MeshRenderer #StaticShadowCaster=True`

![query](query-examples/in_hierarchy_mesh_renderer_static_shadowcaster.png)

### Find objects by layer / tag
`h: tag=Player layer=9`

![query](query-examples/in_hierarchy_tag_layer.png)

### Find all sprites drawn 9-slice style
`h: t:SpriteRenderer #DrawMode=Sliced`

![query](query-examples/in_hierarchy_sprite_renderer_drawmode.png)

### Find all sprites drawn as normal sprite
`h: t:SpriteRenderer -#DrawMode=Sliced`

![query](query-examples/in_hierarchy_sprite_renderer_draw_mode_excluded.png)

### Find all GameObjects referencing a specific prefab
`h: t:SpriteRenderer ref="Assets/Prefabs/Crystal.prefab"`

![query](query-examples/prefabs_usage.png)

### Give me all meshes that has no LOD and the triangle count is larger than 2000
`h: -t:LODGroup t:MeshRenderer vertices>2000`

![query](query-examples/in_hierarchy_lodgroup_mesh_renderer_vertices.png)

### Give me the position and radius of all the lights that casts shadows
`h: t:Light #m_Shadows.m_Type=Soft`

![query](query-examples/in_hierarchy_light_shadowtype.png)

### Find all shadow casting light with a diameter bigger than 5m
`h: t:Light #m_ShadowRadius<0.3`

![query](query-examples/in_hierarchy_light_shadow_radius.png)

### Find all objects lower than the ground
`h: #m_LocalPosition<(,0,)`

`h: y<0`

![query](query-examples/objects_lower_than_ground.png)

### Find all mesh with more than 20 faces in the current scene
`h: faces>1000`

![query](query-examples/in_hierarchy_faces.png)

### Get Playable Director

![query](query-examples/in_hierarchy_playable_director.png)

### Show me all assets used in selected prefab
`h: ref=”Assets/LEGO/Prefabs/LEGO Models/Buildings/Fence.prefab”`

![query](query-examples/in_hierarchy_reference.png)

