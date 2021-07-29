# FAQ
- Error: `RuntimeError: vk::Instance::enumeratePhysicalDevices: ErrorInitializationFailed`
- Solution: This is because you did not install Nvidia driver or your Nvidia driver is broken. Please install Nvidia driver and `vulkan-utils`. You can check the installation of Nvidia driver by running `nvidia-smi`.

