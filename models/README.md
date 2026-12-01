# models

模型文件较大，**不入库**（见 .gitignore：`*.rknn`）。把 `.rknn` 放到本目录即可，`python/detr/`
默认从这里加载（也可用环境变量 `DETR_MODELS` 指定其他目录）。

## 需要的文件名

| 模型 | 文件 |
|---|---|
| RT-DETR v4.0.1 | `rtdetr_tpopt2_mulnpu_nofusemul.rknn` |
| RT-DETR v4.1 | `rtdetr_v41_backbone_int8.rknn` + `rtdetr_v41_decoder_fp16.rknn` |
| DEIMv2-N | `A_int8_kl.rknn` + `B_fp16.rknn` |
| DEIMv2-Pico | `pico_A.rknn` + `pico_B.rknn` |
| DEIMv2-Femto | `femto_A.rknn` + `femto_B.rknn` |
| DEIMv2-Atto | `atto_fp16.rknn` |
| D-FINE-N | `dfine_n_A.rknn` + `dfine_n_B.rknn` |
| D-FINE-S | `dfine_s_fp16.rknn` |
| RF-DETR-Nano | `rfdetr-nano_fold4d_fp16.rknn` |

## 运行

```bash
export LD_LIBRARY_PATH=/path/to/opencl_shim:$LD_LIBRARY_PATH   # GridSample 走 GPU 需要
python3 python/detr/infer.py --list
python3 python/detr/infer.py --model deimv2-n --image uav.jpg
```
