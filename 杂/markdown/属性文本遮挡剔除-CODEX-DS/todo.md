File: e:\blender-git\blender\source\blender\draw\engines\overlay\overlay_instance.cc
976:   /* Read scene depth before the grid and axes write their own one-pixel depth. */
这行注释 只是描述行为 没说原因


File: e:\blender-git\blender\source\blender\draw\intern\draw_manager_text.cc
349:     if (vos.flag & DRW_TEXT_CACHE_OCCLUSION_CULLING) {
350:       return true;
351:     }

全部不需要剔除那不就多遍历一遍吗?

C++ 经常使用flag python呢?


File: e:\blender-git\blender\source\blender\draw\engines\overlay\overlay_instance.cc
1088: GPU_texture_read

每次重新读取开销?