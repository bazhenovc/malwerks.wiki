### Building

`cargo build --release` should do the trick. Please build the release mode, debug mode is unbearably slow.

### Unpacking GLTF

Unpack your GLTF contents to some folder, for example `assets/lantern`. This folder should include the main .gltf file, .bin files and texture files.

### DirectXTex

GLTF importer currently depends on DirectXTex to compress texture files. Download the latest `texconv.exe` and `texassemble.exe` from [DirectXTex releases](https://github.com/microsoft/DirectXTex/releases/) and copy them to `target/release` folder.

### Precomputed BRDF texture

Image-based lighting implementation requires a precomputed DFG texture. Run `cargo run --bin precompute_brdf --release` and wait for it to finish. This uses all available CPU cores and usually takes a few minutes on a 16 core CPU. After this you'll find a `brdf.dds` file, copy it to `assets/lantern/global/` folder.

### Light probe data

There's no built-in light probe baking tool at the moment, so we'll have to use an external light probe. Download some free environment map, for example `field` from [HDRI Hub](https://www.hdri-hub.com/hdrishop/freesamples/freehdri/item/116-hdr-040-field-free) and unpack the contents to `assets/field`

You should be able to see a lot of diffuse and specular images there. Run `cargo run --bin convert_probe --release -- .\assets\field\` and it will generate two .dds cubemaps, `output_iem.dds` and `output_pmrem.dds`. Copy these to `assets\lantern\probe` folder.

Additionally copy `output_iem.dds` to `assets\lantern\probe\output_skybox.dds`, this is mostly used for debugging purposes.

### Running the import tool

After all these steps are done, run `cargo run --bin import_gltf --release -- -i .\assets\lantern\Lantern.gltf`. This will read and process gltf file, compile all shaders, etc and compress all of that with lz4.

This will result in a `assets\lantern\Lantern.world` file which contains all geometry, textures, shaders, etc and is fully self-sufficient.

### Running playground tool

Run `cargo run --release -- -v -i assets\lantern\Lantern.world` and you should be able to see the lantern model on your screen. You can control the camera with `WASD` and mouse right click + drag will rotate the view. Gamepad is also supported, if any gamepads are present you can use left stick to move, right stick to rotate the camera. Shoulder buttons can be pressed to move up and down.