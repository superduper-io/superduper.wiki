1. Activate [the action workflow "Release"](https://github.com/SuperDuperDB/superduperdb/actions/workflows/release.yaml) with the number you'd like to release with `x.y.z`.
2. Download the artifact and install the `*.whl` using a fresh `venv`: `pyenv exec python -m venv .venv`.
3. Run the [minimum working example](https://superduperdb.github.io/superduperdb/getting_started/minimum_working_example.html) in an empty MongoDB database.
4. Navigate to [releases](https://github.com/SuperDuperDB/superduperdb/releases) and publish the draft with 