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
