# The AI model of Ashlar

Ashlar uses this model to find images by their description. It is a changed copy of [TIPSv2-B/14](https://huggingface.co/google/tipsv2-b14) of Google, with the [Apache License 2.0](LICENSE). Google did not make or check this copy.

The files are in the [releases](https://github.com/statikowsky/ashlar-model/releases).

## Changes

- The model has a simple form that Core ML can run on macOS 13 or later.
- The weights have 8 bits.
- The model has two parts: one for images and one for texts. The numbers that they give have the length 1.
- The word list is a text file with one piece in each line. The lines of the control signs and of the single bytes are empty.

## Input and output

| Part | Input | Output |
| --- | --- | --- |
| `image.mlmodelc` | `input`: an image of 448 × 448 pixels, as (1, 3, 448, 448), from 0 to 1 | `output`: 768 numbers |
| `text.mlmodelc` | `input`: 64 numbers of pieces, with 0 at the end, for a text in lower case | `output`: 768 numbers |

In the names of the files, `-` replaces the `/` of the folders: `text.mlmodelc-weights-weight.bin` is `text.mlmodelc/weights/weight.bin`.

## SHA-256

```
39be0167f205d3bd2b9115644a1390572fe06724d53a2a42ffb9e1b37dffc1d1  image.mlmodelc-coremldata.bin
dfc9aa3de4b3da893073f712081dfe26c899dbee0b3a900a616eda18e6a9d3f0  image.mlmodelc-model.mil
0a2a228c93a79357920e3680715b3555cb000fc768a04ed0267a3502b6b24eef  image.mlmodelc-weights-weight.bin
8fd9716c6e0071e9fdfad857e76d9913e13f1ac9714d267267cd3c6ce3f877dd  text.mlmodelc-coremldata.bin
4d86bc3c08591cf9ca2972dc4cde7f458927b874f8c33e119c3d201e519e30b2  text.mlmodelc-model.mil
d88df6f5cbd464e5fcde8a4599d7287065221ba72318bd5463ec1774a478cab9  text.mlmodelc-weights-weight.bin
244a2402413123cdd7c5975f8dd9fa3a0bb8c59f011590e52507f935b16d8f0d  words.txt
```
