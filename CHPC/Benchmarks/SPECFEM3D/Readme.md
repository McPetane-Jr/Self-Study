## ParaView Issue
1. **Problem**:
After the baseline simulation ran successfully, we attempted generating the .mp4 animation using the packaged `ParaView` visualisation workflow. The simulation successfully produced HDF5 and XDMF surface data, `ParaView` failed to render due to the abscence of an OpenGL rendering backend.

2. **Inspection**:
Some inspections were done and the observed errors included failure to initialize the rendering environment by `GLX`, `EGL` and unavailable `OSMesa` support. After inspecting the packaged `ParaView` it was found that the `Mesa`rendering dependencies were unavailabe.

3. **Fix**:
The eventual fix was to create an isolated nix shell containing `Mesa` rather than changing the cluster OS configurtion. The software rendering was then configured through `LLVMpipe` and verified `OpenGL` functionality using `glxinfo`.

Once OpenGL was working we rerendered the animation using `ParaView`.

---
