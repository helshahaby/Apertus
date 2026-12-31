# Hack Apertus x Galaxus: product image classification

The data of the challenge. The task, the model rules, the evaluation and the submission are described in challenge_description.md
of github.com/HackApertus/zurich-galaxus.

## Files

| File | Content |
| --- | --- |
| train.csv, train_images/ | 11,876 labeled images of 7,260 products |
| dev.csv, dev_images/ | 5,261 unlabeled images of 3,371 products, scored on the public leaderboard |
| final_encrypted.bin | 5,292 unlabeled images of 3,487 products with final.csv, scored on the private leaderboard |
| sample_submission.csv | every dev and final image_id in the submission format |
| labeling_guideline.md | the classes and how the labels were set |
| labeling_guideline.pdf | the same guideline with example images from train.csv |
| metric.py | the leaderboard metric, to score locally |
| README.md | this file, the Data page on Kaggle |

22,429 images of 14,118 products from 1,619 product types, about 5.8 GB. Train, dev and final share no product. A few
pictures still appear in more than one part, such as brand logos, placeholders and the same photo used for two
products. The images are JPEG or PNG, at most 2048 pixels on the longest side, without metadata. A few are tiny, down
to 1 x 1 pixel, or thin strips.

## Transparent images

About 4% of the images are PNGs with a transparent background. The shop and the labeling app show them on white,
so their background is labeled white. A plain `image.convert("RGB")` often turns the transparent area black. Our
Qwen baseline composites onto white with this function, from our production code:

```python
from PIL import Image

def opaque_rgb_on_white(image):
    if image.mode not in ("RGBA", "LA", "PA") and "transparency" not in image.info:
        return image.convert("RGB")
    rgba = image.convert("RGBA")
    canvas = Image.new("RGBA", rgba.size, (255, 255, 255, 255))
    canvas.alpha_composite(rgba)
    return canvas.convert("RGB")
```

## Final images

final_encrypted.bin is an encrypted 7z archive with final.csv and final_images/. Its passphrase follows on 28 November
at 13:00 CET in Discord and in the Discussion tab. Before that, check the download, SHA-256
`4b37a260c9fcc0325e8ee43ec5db1519dea7ff6ced0d918fb691c1c563506465`, and that `7z x final_encrypted.bin` asks for the
passphrase. On a Mac, Archive Utility fails; use `7zz` from `brew install sevenzip`.

A notebook or a script cannot answer the prompt, so pass the passphrase:

```
7z x -p'PASSPHRASE' -ofinal final_encrypted.bin
```

or in Python, after `pip install py7zr`:

```python
import py7zr

with py7zr.SevenZipFile("final_encrypted.bin", password="PASSPHRASE") as archive:
    archive.extractall("final")
```

In a Kaggle notebook the input folder is read-only, so extract into /kaggle/working.

## Columns

| Column | Meaning |
| --- | --- |
| image_id | anonymous image id, the row id of the submission |
| product_id | anonymous product id, shared by the images of one product |
| image_path | path of the image relative to the folder of its csv file |
| product_title, product_type, brand, category, subcategory | product context from our catalog |

train.csv adds three columns per dimension, here for subject:

| Column | Meaning |
| --- | --- |
| subject | the class |
| subject_source | human: set or confirmed by a labeler; model: an unchecked prelabel |
| subject_relevant | false where the relevance rules make the dimension meaningless; such cells are not scored |

About a fifth of the train label cells are model prelabels, mostly where the dimension is not relevant. Where it is
relevant, over 99.7% of the train labels are human, except in text_language with 59%: its prelabels are mostly none
or English. Dev and final are scored on human labels only.

## Use of the data

For this hackathon only: no commercial use, no passing on, also not to other teams, and delete it afterwards. Image
files, csv files and labels never go into your repository or your published weights; a few images in your pitch,
video or technical report are fine.
