Docker is used to create a portable environment where the entire pipeline can run without the need to manually install any tools.

### Dockerfile Summary

- **Base Image**: Ubuntu 22.04
- **Tools Installed**:
  - `bedtools`, `gtf2bed`, `convert2bed` from BEDOPS
  - `bash`, `less`, and other basic utilities
- **Script**: `gsh.sh` is placed in `/usr/local/bin` and made executable.
- **CMD**: Default command is to run the pipeline script.

### Build your own Docker image (Optional)

```bash
docker build -t gsh-docker-v3 .