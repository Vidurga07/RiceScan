# RiceScan

Severity estimation of rice leaf diseases using a hybrid SAM + U-Net framework with a Gradio farmer dashboard.

## Dataset
- Images: https://data.mendeley.com/datasets/fwcj7stb8r/1
- Masks (RiceSeg-5932): https://data.mendeley.com/datasets/92jc6w6mcy/1

## How to run
Open RiceScan.ipynb in Google Colab (T4 GPU), upload the two dataset archives to Google Drive and run the cells in order.

## Results (2,000-image subset)
| Metric | Value |
|---|---|
| Test Dice | 0.793 |
| Test IoU | 0.670 |
| Grade accuracy | 92.7% |

Note: the dataset has no true leaf masks, so the benefit of the SAM leaf mask is not yet confirmed.

## Demo video
https://drive.google.com/file/d/1Xqgh_dFOogtnRQhaFw1vHrUoa9Rh10lr/view?usp=sharing

![Image and mask pairs](pairs_overlay.png)
![Training curve](exp3_cosine_curve.png)
![Worst cases](worst10.png)
