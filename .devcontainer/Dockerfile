# Use the official Swift image
FROM swift:5.9

# Install additional dependencies
RUN apt-get update && apt-get install -y \
    libpython3-dev \
    python3-lldb \
    && rm -rf /var/lib/apt/lists/*

# Create a directory for our project
WORKDIR /workspace

# Set up LLDB Python module link
RUN ln -s /usr/lib/llvm-14/lib/python3.10/dist-packages/lldb/* /usr/lib/python3/dist-packages/lldb/ 2>/dev/null || true

# Default command
CMD ["/bin/bash"]