# images
Beautiful AI images such as Dalle2.

Dalle 2 is still available (as of June 12, 2025), and it can output up to 10 images per request. At 1024x1024 size, one image is $0.02: ten are $0.2.
Dalle 2 was released April-November 2022, and it's famous for its realistic, crude, sometimes childish, more often plainly chaotic style.
It does not rewrite prompts, unlike its successors Dalle 3 and gpt-image-one. It does not seem to have moderation either.
A prompt can have max 1000 characters, unlike 4000 for Dalle 3 and 32000 for gpt-image-one.

For a 256x256 image, it's $0.016.
For a 512x512 image, it's $0.018.

As of 12 May 2026, DALLE-2 and DALLE-3 are no longer in public access.<br>The repository now includes `gpt-image-1` images, classified into folders per quality level. It is of note that only the `high` level seems to express the infamous yellow filter.

`chatgpt` is the free chatgpt.com image generator. The current image on it was made on 3 November 2026, which probably means GPT Image 2.5 Flare.

`gpt-image-25_max` uses "max" quality. As it's not 2.6 yet, then there's no complexity parameter. When that time comes, I will probably set it to max too.

Newly generated images on sunburst are 1920x1920, excepting on sunburstmax.py, where edited images just 1024x1024. However, after seeing excellent results at 1920x1920, I recommend dsunburstmax.py to make sure both methods are better.
