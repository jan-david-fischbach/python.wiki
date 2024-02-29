---
marp: true
theme: uncover
class: invert
---

## TL;DR
Setup an empty git repository **first**!

then run
``` bash
pip install cookiecutter
cookiecutter gh:jan-david-fischbach/python
```
and follow the instructions

---

## Step by Step

---

### Step 1: New Gitlab-Repo
<!-- Let's first set up a new repo in the KIT-Gitlab: -->

---
<!-- class:  -->
![w:600 01_NewProject](https://github.com/jan-david-fischbach/python/assets/92856893/3d61ba26-33de-498a-b40a-7a32bbabfada)

---

![w:600 02_NewProject2](https://github.com/jan-david-fischbach/python/assets/92856893/63752361-85a8-452f-97c4-fb71544e21cd)

---

![w:600 03_Readme](https://github.com/jan-david-fischbach/python/assets/92856893/017fb312-93d5-4b43-a05c-41f6318c9ece)

---

![w:600 04_NewProject3](https://github.com/jan-david-fischbach/python/assets/92856893/43207e45-cfcb-460c-9d05-af8e672f4f29)

---
<!-- class: invert -->
### Step 2 (Optional): Set up virtual environment

``` bash
mamba create -n playground
conda activate playground
mamba install python=3.10
```

---

![w:700 mamba](https://github.com/jan-david-fischbach/python/assets/92856893/54e32e9b-bfaf-497f-b906-63238f0488f2)

---
### Step 3: Install and run `cookiecutter`

``` bash
pip install cookiecutter
cookiecutter gh:jan-david-fischbach/python
```

---

Install:

![w:700 pip](https://github.com/jan-david-fischbach/python/assets/92856893/a08290a8-f251-4235-ba4a-e3007fae39a7)

---
Run:

![w:500 cookie](https://github.com/jan-david-fischbach/python/assets/92856893/880c9691-8f96-44b1-a97c-de5e3474c61b)

Use the browser URL of the repo for the `package_url` and the URL you'd use for cloning as the `git_remote`.

---

### Done: Repo

<!-- class:  -->

![w:500 10_works](https://github.com/jan-david-fischbach/python/assets/92856893/ddcf3332-6920-46bc-be8a-f0ccae76853a)

---

<!-- class: invert -->

### And Now

---

#### Write README

![w:500 12_VSCode_README](https://github.com/jan-david-fischbach/python/assets/92856893/afd3daf6-6182-41cf-9c79-f3620eff95b3)

---

#### Add Requirements

![w:500 15_Requirements](https://github.com/jan-david-fischbach/python/assets/92856893/f1e97d56-469a-4a55-a6b3-c96656bacbc4)

---

#### Add Source Code

![w:500 20_add](https://github.com/jan-david-fischbach/python/assets/92856893/cc9a57d6-d947-4a8a-8ecc-1ed08ce2d1d2)

---

#### Use Intellisense

![w:500 25_hints](https://github.com/jan-david-fischbach/python/assets/92856893/4ba32ab4-dc9c-49f1-a24d-8ba6af1dd045)

---

#### Write Tests

![w:500 30_tests](https://github.com/jan-david-fischbach/python/assets/92856893/cda366bc-a72b-4750-883a-dda87ca40e67)

---

<!-- When using vscode you can configure it to recognize your tests: -->

![w:600 32_pytest](https://github.com/jan-david-fischbach/python/assets/92856893/6480477c-a612-4aec-9dab-e6f2a02bebf6)

---

![w:600 33_tests_ui](https://github.com/jan-david-fischbach/python/assets/92856893/52270d7a-f614-4991-9d83-b8f659382351)

---

![w:600 34_fail](https://github.com/jan-david-fischbach/python/assets/92856893/6697548b-2abd-47c2-80cc-699bcecf6b0b)

---

#### Enjoy CI/CD

---

<!-- class:  -->

![w:600 40_Warning](https://github.com/jan-david-fischbach/python/assets/92856893/bdd537a3-592f-4b42-baa0-38d39f73c427)

---

![w:600 41_warning-2](https://github.com/jan-david-fischbach/python/assets/92856893/917ee267-ec09-441f-a104-4c8af04f2dc1)

---

![w:600 42_Warning3](https://github.com/jan-david-fischbach/python/assets/92856893/dc1bf6be-946f-46dc-a41e-3d5ff9b96ed5)

---
<!-- class:  invert -->
#### Enjoy automated documentation

---
<!-- class:  -->
![w:600 99_docs](https://github.com/jan-david-fischbach/python/assets/92856893/26ae6c05-5d80-4941-8712-f4161e878de1)


