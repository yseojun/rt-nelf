# RT-NeLF: A Framework for Real-Time Light Field Video Streaming using Codec-Friendly Neural Representations

**ACCV 2026** · Seojun Yang, Hyunmin Jung · Seoul National University of Science and Technology

[Project Page](https://yseojun.github.io/rt-nelf/) | [Paper](paper.pdf) | [Poster](poster.pdf)

RT-NeLF is an end-to-end framework for real-time streaming of long-duration Light Field Video.
Per-frame explicit 4D voxel grids and a shallow MLP shared across a Group of Frames (GOF) form a hybrid neural light field.
The grids are rearranged into 2D frames (Angular-Spatial-Feature ordering) and compressed with standard video codecs,
enabling adaptive bitrate streaming at about 29 fps in a web-based viewer.

## TODO
- [ ] CVF open-access link
- [ ] Demo video

## Citation
```bibtex
@inproceedings{yang2026rtnelf,
  title     = {RT-NeLF: A Framework for Real-Time Light Field Video Streaming using Codec-Friendly Neural Representations},
  author    = {Yang, Seojun and Jung, Hyunmin},
  booktitle = {Proceedings of the Asian Conference on Computer Vision (ACCV)},
  year      = {2026}
}
```
