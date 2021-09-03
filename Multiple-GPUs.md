If you run ManiSkill on a machine with multiple GPUs and rendered RGB-D images or point cloud, it is possible for you to see images like [this](https://drive.google.com/file/d/16hW4cRRLr7_jLy0SAb88OcJj16Rhj0X5/view?usp=sharing).

To solve this issue, you can try to set the environment variable `CUDA_VISIBLE_DEVICES`.
For example, you can run `CUDA_VISIBLE_DEVICES=0 python xxxxxx`.
And you may need to enumerate your cuda device id (0,1,2,...) to see which one gives you the correct rendering result.