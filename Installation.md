Stego Suite uses [Hatch](https://hatch.pypa.io) for dependency management and virtual environments. Hatch can be installed with `pip install hatch` among [other methods](https://hatch.pypa.io/latest/install/).

Once you have hatch, all you need to do is run `hatch run main` in the repository root to launch the app. Hatch will automatically take care of running the app in a virtual environment with the necessary dependencies.

## Development

There are some extra hatch commands set up for development:

- `hatch run hooks`: Install pre-commit linting hooks. You only need to run this once.
- `hatch run lint`: Run linting checks, which tell you when there are style issues in your code.
- `hatch run fmt`: Run code formatting to automatically enforce style consistency.
- `hatch run test`: Runs the tests in the `tests` directory.
