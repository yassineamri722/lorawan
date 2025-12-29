FROM debian:bookworm-slim

WORKDIR /sim

# Install required libraries
RUN apt-get update \
 && apt-get install -y libc6 libstdc++6 \
 && rm -rf /var/lib/apt/lists/*

# Copy simulator binary
COPY ./lwnsimulator /sim/lwnsimulator

# Copy config
COPY ./config.json /sim/config.json

# Make binary executable
RUN chmod +x /sim/lwnsimulator

# Expose simulator ports
EXPOSE 8000/tcp
EXPOSE 8001/tcp

# Run simulator
CMD ["./lwnsimulator", "-c", "/sim/config.json"]
