# Advent-of-Shaders
GPU Compute shader solutions to Advent of Code, written in Slang using Vulkan 1.4.

## BUILD INSTRUCTIONS:
1. Install Vulkan
2. Install cmake
3. open project in Visual Studio / CLion (other IDEs are available) and build with cmake

## Why?
Fun. The problems this year so far have often had very iterative solutions, so I wondered if they would be sped up by running in a very parallelised manner across GPU threads rather than on a traditional single CPU thread.

To provide a good comparison of the effect of using the GPU, every solution will have a comparable C++ version designed to run on a single thread. Times are based on my personal setup:

| Category | Spec |  
| --- | --- |  
| CPU | Intel Core Ultra 7 155h |
| GPU | NVIDIA RTX 4050 (115W) |
| RAM | 16GB DDR5 (5600MT/s) |
| VRAM | 6GB GDDR6 |
| OS | Windows 11 / Arch Linux |

I wonder if the OS makes a difference… times will be calculated on both.
