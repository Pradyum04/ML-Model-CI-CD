# ML Model CI/CD Lab

A model-serving automation exercise with Python application code, model training, tests, Docker and GitHub automation configuration.

## Layout

- `app/app.py`: application.
- `app/train_model.py`: training script.
- `app/test_app.py`: test source.
- `app/requirements.txt`: dependencies.
- `app/model.pkl`: serialized model artifact; only load trusted artifacts.
- `Dockerfile`: container build.
- `.github/`: automation configuration.

Review the test source and workflow configuration before execution. Use a virtual environment and regenerate model artifacts from trusted training code where practical.

Related: [Docker, Terraform and AWS deployment lab](https://github.com/Pradyum04/ML-Model-Deployment-using-Docker-Terraform-and-AWS).

Tests and workflows were not executed during this documentation update.
