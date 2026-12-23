# Third-party components

The installer downloads these components from their authors' own addresses. Each one keeps its own license.

| Component | Used for | License |
|---|---|---|
| FFmpeg (gyan.dev essentials build) | reading and writing video | GPL v3 |
| anime-segmentation, `isnetis.onnx` (SkyTNT) | character cutout | Apache-2.0 |
| ONNX Runtime | runs the cutout model | MIT |
| Real-ESRGAN (xinntao) and Real-CUGAN (bilibili), ncnn builds | upscale | BSD-3-Clause / MIT |
| rife-ncnn-vulkan (nihui) and RIFE models | interpolation | MIT |
| GMFSS_Fortuna (98mxr) | interpolation for anime | MIT |
| Practical-RIFE 4.26 (hzwer), network code in `ai/rife426` and weights | interpolation with less ghosting | MIT |
| PyTorch, ROCm (AMD) | runs the models | BSD / AMD licenses |
| NormalCrafter (Bin et al.), code only, no weights | Relight engine | Apache-2.0 |
| Grounding DINO base (IDEA-Research) | Parallax: finds objects by name | Apache-2.0 |
| SAM 2.1 hiera large (Meta) | Parallax: cuts objects out | Apache-2.0 |
| LaMa big-lama (Samsung Research, advimman), file served by Sanster | Parallax: fills the area behind a moved object | Apache-2.0 |
| SAM2Anime v1 (Zarxrax), a fine-tune of SAM 2.1 Hiera Base Plus (Meta), converted to Safetensors; the mask decoder was retrained for EWFtools and is averaged with the original one | Smart Mask: anime character mode | Apache-2.0 |
| Depth Anything V2 Small (Depth Anything Team) and DINOv2 (Meta); 3D Depth Eco is an INT8 ONNX conversion of it | 3D Depth and Parallax depth maps | Apache-2.0 |
| Lotus (EnVision-Research), derived from Stable Diffusion 2 | Relight normal map | Apache-2.0 / CreativeML OpenRAIL++-M |

