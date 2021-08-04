# FAQ

**Q: `RuntimeError: vk::Instance::enumeratePhysicalDevices: ErrorInitializationFailed`**

A: This is because you did not install Nvidia driver or your Nvidia driver is broken. Please install Nvidia driver and `vulkan-utils`. You can check the installation of Nvidia driver by running `nvidia-smi`.

**Q: `Segmentation fault (core dumped)`**

A: Try setting the environment variable `VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.json`. Make sure the file `/usr/share/vulkan/icd.d/nvidia_icd.json` exists.
