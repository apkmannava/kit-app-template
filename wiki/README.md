So far, the structure we have actually created is roughly:

```text
/home/dl9bgrcy3/
├── kit-app-template/
│   ├── source/
│   │   └── apps/
│   │       ├── mannava.isp_camera.kit
│   │       └── mannava.isp_camera_streaming.kit.disabled
│   │
│   ├── _build/
│   │   └── linux-x86_64/
│   │       └── release/
│   │           ├── kit/
│   │           └── extscache/
│   │
│   ├── repo.toml
│   ├── repo.sh
│   └── ...
│
└── isp_camera_test.usda
```

### What each part is

```text
kit-app-template/
```

This is the **Omniverse Kit application project**.

```text
source/apps/mannava.isp_camera.kit
```

This is your custom Omniverse application definition. We added dependencies such as:

```text
omni.sensors.nv.camera
omni.usd.schema.omni_sensors
```

```text
isp_camera_test.usda
```

This is currently your **virtual camera asset / saved USD stage**.

It contains things such as:

```text
/World/Camera_01
/World/TestCube
/World/DomeLight

/Render/CameraSensorRenderProduct
/Render/Vars/HdrColor
/Render/Vars/OmniCameraSensorPreIsp
```

and the camera configuration:

```text
BGGR
exposure
ISO
f-stop
sensor schema
RAW-related settings
```

So at the moment, your virtual camera is mainly represented by:

```text
isp_camera_test.usda
```

while the runtime environment is:

```text
kit-app-template/source/apps/mannava.isp_camera.kit
```

We have **not yet created** a dedicated structure like:

```text
virtual_camera/
├── camera/
├── scripts/
├── config/
└── ipc/
```

That would be the next cleanup/refactoring step.