Docker is used to create a portable environment where the entire pipeline can run without the need to manually install any tools.

### Dockerfile Summary

- **Base Image**: Ubuntu 22.04
- **Tools Installed**:
  - `bedtools`, `gtf2bed`, `convert2bed` from BEDOPS
  - `bash`, `less`, and other basic utilities
- **Script**: `gsh.sh` is placed in `/usr/local/bin` and made executable.
- **CMD**: Default command is to run the pipeline script.

We provide a ready-to-run Docker image that contains required tools and scripts. However, if you are interested in modifying the `gsh.sh` script, or using other tools instead of/in addition to what we provide, you can make the necessary changes and build your own Docker image as described below:

### Build your own Docker image (Optional)

```bash
docker build -t gsh-docker-custom .