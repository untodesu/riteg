<p align="center">
  <img src="docs/app_icon.png" width="192" alt="RITEG icon, a VHS tape">
</p>

# RITEG.V2

RITEG stands for Real-time-ish Image Translation enhanced with GLSL. It runs Shadertoy-style shaders on your images: a Lua script connects the shader passes, and the result goes to a window or into files. A VHS filter is included.

[Documentation](https://untodesu.github.io/riteg/) | [Releases](https://github.com/untodesu/riteg/releases) | [VHS.V8 demo on YouTube](https://www.youtube.com/watch?v=WoGiQ-buKwk)

| Input | VHS |
|---|---|
| <img src="media/vhs43.02.png" width="400" alt="Color bars"> | <img src="docs/project.vhs43.02.png" width="400" alt="Color bars with the VHS filter"> |
| <img src="media/vhs43.05.png" width="400" alt="Plane carrying a space shuttle"> | <img src="docs/project.vhs43.05.png" width="400" alt="The same plane with the VHS filter"> |

More examples in 4:3 and 16:9 are in the [documentation](https://untodesu.github.io/riteg/).

## Running

There are builds for Windows and Linux on the [releases page](https://github.com/untodesu/riteg/releases). You need a terminal and a GPU with OpenGL 3.3.

```
riteg project/VHS.V8.lua -loader oneshot -ipath media/vhs43.01.png
```

For a sequence of frames, use the `sprintf` loader and saver. Numbering starts at 1, and the output folder has to exist:

```
riteg project/VHS.V8.lua -loader sprintf -iformat in/%04d.png -saver sprintf -oformat out/%04d.png -omaxframes 300
```

All options are listed in [Running RITEG.V2](docs/01.running.md).

### VHS.V9

The newer filter simulates the tape and the deck separately. It is not part of the 2.5.1 release, so you have to build RITEG from `main` to use it.

```
riteg project/VHS.V9.lua -loader oneshot -ipath media/vhs43.01.png -tape old -deck good -fps 30
```

| Option | Presets |
|---|---|
| `-tape` | `new`, `used`, `old`, `veryold`, `damaged`, `wrecked` |
| `-deck` | `good`, `worn`, `old`, `bad`, `dead` |
| `-signal-speed` | `sp`, `lp`, `ep` |

The comment at the top of [`VHS.V9.lua`](project/VHS.V9.lua) explains every other option.

## Projects

A project is a Lua file with one or more shader nodes:

```lua
local example = riteg.node(riteg.program([[
    void mainImage(out vec4 fragColor, in vec2 fragCoord)
    {
        vec2 uv = fragCoord / iResolution.xy;
        vec3 col = 0.5 + 0.5 * cos(iTime + uv.xyx + vec3(0.0, 2.0, 4.0));
        fragColor = vec4(col, 1.0);
    }
]]), 640, 480)

riteg.display(example)
```

The [Lua API](docs/02.project.md) and the [differences to Shadertoy](docs/03.shadertoy.md) have their own pages.

## Building

You need CMake 3.25 or newer, a C99 and a C++20 compiler.

```
cmake --preset common-release
cmake --build --preset common-release
```

Other ways to build are in [Compiling RITEG.V2](docs/00.compiling.md).

## License

[BSD-2-Clause](LICENSE.txt), third-party licenses are listed [here](docs/04.license.md). VHS.V9 uses parts of [VHS compression](https://www.shadertoy.com/view/tsfXWj) by mpalko, [NTSC filter](https://www.shadertoy.com/view/wlScWG) by Hatchling and [ntsc-rs](https://github.com/ntsc-rs/ntsc-rs).
