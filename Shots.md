## shots/

See the "Naming Conventions" section below for details on the fields that make up a Shot Name.

### &nbsp;&nbsp;&nbsp;anim/

- *animation department: Maya files*
  
  ```[ShotName] / [ShotName]_anim_[ver]_[artist].ma```
  
  example:
  ```
  anim/
    AGM_067_0015/
      AGM_067_0015_anim_v01_jdoe.ma
  ```
  
### &nbsp;&nbsp;&nbsp;fx/
  
- *effects department: Maya files*
  
  ```maya / [ShotName] / [ShotName]_fx_[ver]_[artist].ma```
  
  example:
  ```
  fx/
    maya/
      AGM_067_0015/
        AGM_067_0015_fx_v01_bsmith.ma
  ```

- *effects department: Houdini files*
  
  ```houdini / [ShotName] / [ShotName]_fx_[ver]_[artist].hip```
  
  example:
  ```
  fx/
    houdini/
      AGM_067_0015/
        AGM_067_0015_fx_v01_bsmith.hip
  ```

### &nbsp;&nbsp;&nbsp;light/
  
- *lighting department: Maya files*
  
  ```maya / [ShotName] / [ShotName]_light_[ver]_[artist].ma```
  
  example:
  ```
  light/
    maya/
      AGM_067_0015/
        AGM_067_0015_light_v01_bsmith.ma
  ```
  
- *lighting department: Nuke files for slapcomps* (note that the version of the Nuke file should echo the corresponding Maya file)
  
  ```nuke / [ShotName] / [ShotName]_light_[ver]_[artist].ma```
  
  example:
  ```
  light/
    nuke/
      AGM_067_0015/
        AGM_067_0015_light_v01_bsmith.nk
  ```

  
### &nbsp;&nbsp;&nbsp;publish/
  
- *published files: Alembic caches*
  
  ```Alembic / [ShotName] / [ShotName]_[AssetName]_[ver]_[artist].abc```
  
  example:
  ```
  publish/
    Alembic/
      AGM_067_0015/
        AGM_067_0015_bottleRocket_v01_bsmith.abc
  ```
- *published files: OpenVDB*
  
  ```vdb / [ShotName]/  [ShotName]_[EffectName]_[artist]_[ver].vdb```
  
  example:
  ```
  publish/
    vdb/
      AGM_067_0015/
        AGM_067_0015_smoke_v01_bsmith.vdb
  ```
  
- *published files: downsized JPG sequence for animation (baked view)*
  
  ```ref_footage / [ShotName] / [ShotName]_ref_[ver]_[artist].####.jpg```
  
  example:
  ```
  publish/
    ref_footage/
      AGM_067_0015/
        AGM_067_0015_ref_v01_bsmith.0001.jpg
  ```


- *published files: neutralized plates (ACEScg)*
  
  ```neut_footage / [ShotName] / [ShotName]_neutCG_[ver]_[artist].####.exr```
  
  example:
  ```
  publish/
    neut_footage/
      AGM_067_0015/
        AGM_067_0015_neutCG_v01_bsmith.0001.exr
  ```
  
- *published files: degrained plates (ACEScg)*
  
  ```degrained_footage / [ShotName] / [ShotName]_neutCG_[ver]_[artist].####.exr```
  
  example:
  ```
  publish/
    degrained_footage/
      AGM_067_0015/
        AGM_067_0015_degrain_v01_bsmith.0001.exr
  ```
