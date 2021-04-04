## Makefile Updates

This step is technically optional, but should go hand in hand per stage (or clumps of stages) to help determine what to do.

For this example, we'll be using the `cool_scene` stage found in the template.

### *Use Case 1:* I want to add a step to render a blender file _on a specific **stage**_.

```makefile
cool_scene_render: blender/cool_scene.blend
  python3 scripts/render.py --stage cool_scene
```

1. Add an extra step in `Makefile` found at root dir.
2. If you're rendering a blender file:
  1. add the blend file as a dependency to that step
  2. ensure the arg for `--stage` is the same name as the stage in `config.yaml`
  3. save and run `make cool_scene_render`

### *Use Case 2:* I want to run a python file _**within**_ a blender file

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
| `--python scripts/get_path.py` | the file (again, technically a relative path from within the docker container) |