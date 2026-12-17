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
| PyTorch, ROCm (AMD) | runs the models | BSD / AMD licenses |
| NormalCrafter (Bin et al.) | Relight normal map | Apache-2.0 |
| Stable Video Diffusion (Stability AI), the base of NormalCrafter | Relight | Stability AI Community License |
| Grounding DINO base (IDEA-Research) | Parallax: finds objects by name | Apache-2.0 |
| SAM 2.1 hiera large (Meta) | Parallax: cuts objects out | Apache-2.0 |
| LaMa big-lama (Samsung Research, advimman), file served by Sanster | Parallax: fills the area behind a moved object | Apache-2.0 |
| SAM2Anime v1 (Zarxrax), a fine-tune of SAM 2.1 Hiera Base Plus (Meta), converted to Safetensors without retraining | Smart Mask: anime character mode | Apache-2.0 |
| Depth Anything V2 Small (Depth Anything Team) and DINOv2 (Meta); 3D Depth Eco is an INT8 ONNX conversion of it | 3D Depth and Parallax depth maps | Apache-2.0 |
| Lotus (EnVision-Research), derived from Stable Diffusion 2 | Relight normal map | Apache-2.0 / CreativeML OpenRAIL++-M |

**Powered by Stability AI.** The Community License allows commercial use of Stable Video Diffusion for those
with less than US$ 1 million in yearly revenue, after registering at https://stability.ai/license.
