# How to create a stage

Create a new entry in `config.yaml` that consists of a few things:

```yaml
scene:
  buffer_frames: 1-9,11-20      # frames 1 through 20 except 10
  force_update: false           # force frame to rerender, even if file exists
  render_output: 'imgs/buffer/' # where to put the output of that file
  engine: CYCLES                # EEVEE support coming soon
  blend_file: scene.blend       # the blend file in question
  render_format: PNG            # what format the output should be in
  blender_flags: ''             # parameters for blender to be used in the docker call
```

## Breakdown of each item

| keyword | description |
| -- | -- |
| `scene:` | the **name of the stage** |
| `buffer_frames:` | **which frames to ensure exist** after this run; comma-separated value, use dashes to denote ranges <br> _(**note:** this doesn't necessarily mean it will be rendered, just existence ensured)_ |
| `force_update:` | force render of frame, **even if it exists**; overwrites existing file |
| `render_output:` | **output directory** to place frames/movie file |
| `engine:` | **`CYCLES`** only for now (note: `EEVEE` not supported yet) |
| `blend_file:` | **filename** inside `blender/` to render |
| `render_format:` | **one** of the following `PNG`, `JPEG`, `AVIRAW` (**note:** when rendering in movie format (e.g. AVIRAW), add `-a` to `blender_flag`|
| `blender_flags:` | extra parameters for the blender cli call; [please see options here](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html) |

## Makefile Updates

This step is technically optional, but should go hand in hand per stage (or clumps of stages) to help determine what to do.

For this example, we'll be using the `cool_scene` stage found in the template.

### I want to add a step to render a blender file _on a specific **stage**_.

```makefile
cool_scene_render: blender/cool_scene.blend
  python3 scripts/render.py --stage cool_scene
```

1. Add an extra step in `Makefile` found at root dir.
2. If you're rendering a blender file:
  1. add the blend file as a dependency to that step
  2. ensure the arg for `--stage` is the same name as the stage in `config.yaml`
  3. save and run `make cool_scene_render`

### I want to run a python file _**within**_ a blender file

```makefile
get_paths:
	docker run --rm -v ${PWD}/blender/:/blender/ -v ${PWD}/scripts:/scripts -v ${PWD}/config.yaml:/config.yaml tennisgazelle/blender-pipeline:latest blender/cool_scene.blend --python scripts/get_path.py
```

1. Add an extra step inside `Makefile` found at root dir.
2. Place the command found above inside it

| bash | what it means |
| -- | -- |
| `docker run --rm -v` | run docker on an image that will execute and then die |
| `-v ${PWD}/somedir/:/somedir/` | copy this directory to the same directory inside the docker container/image; make sure to do this for both your blender directories, your config, your script, and any other dependencies you need to run |
| `tennisgazelle/blender-pipeline:latest` | the docker image specific for this |
| `blender/cool_scene.blend` | the blender file to render (the path is technically within the dockerfile, so wherever you place it from where you specify it _(see a few bullet points ago)_) |
| `-- python scripts/get_path.py` | the file (again, technically a relative path from within the docker container) |