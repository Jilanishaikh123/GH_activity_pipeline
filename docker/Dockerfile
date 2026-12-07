FROM public.ecr.aws/glue/aws-glue-libs:6.0

# Use root temporarily to install project dependencies
USER root

# Set project working directory
WORKDIR /home/hadoop/workspace

# Copy the project dependency metadata
COPY pyproject.toml /tmp/pyproject.toml

# Read depdendencies from pyproject.toml and install them
RUN python3.13 -c 'import tomllib, sys, subprocess; \
    p=tomllib.load(open("/tmp/pyproject.toml", "rb")); \
    deps = p["project"].get("dependencies", []) + p["project"].get("optional-dependencies", {}).get("dev", []); \
    subprocess.check_call([sys.executable, "-m", "pip", "install", "--no-cache-dir", *deps])'

#Use the default AWS glue user
USER hadoop