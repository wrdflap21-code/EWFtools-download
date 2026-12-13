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
| Lotus (EnVision-Research), derived from Stable Diffusion 2 | Relight normal map | Apache-2.0 / CreativeML OpenRAIL++-M |
| LaMa (advimman), TorchScript build from Sanster/models | Parallax background | Apache-2.0 |
| Depth Anything V2 Small | Parallax depth | Apache-2.0 |
| DINOv2 (Meta), code included in the panel | Parallax depth | Apache-2.0 |
| Grounding DINO base (IDEA-Research) | Parallax: finds objects by name | Apache-2.0 |
| SAM 2.1 hiera large (Meta) | Parallax: cuts objects out | Apache-2.0 |

**Powered by Stability AI.** The Community License allows commercial use of Stable Video Diffusion for those
with less than US$ 1 million in yearly revenue, after registering at https://stability.ai/license.
