# Bakery

By using bakery you can make your baked lighting look a lot better than with Default Lightmapper. (Although this all comes down to personal preference). Bakery does require an RTX 20 series card or newer to be used to its full potential.

## Setting up Bakery Lighting Settings

![image](https://github.com/user-attachments/assets/40ec9d2e-b771-4181-bd29-003bad4cde83)

Factors:

**Resolution**

Resolution is how many pixels occupy a Lightmap. This can DRASTICALLY increase RAM usage and Bake time. Although it does make the lighting look really good. On average you should keep this at 1024-2048 if you want your map to perform well on quest or any lower platform.

**Texels Per Unit**

Texels per unit is the value that everyone treats wrong. People think bakery is bad because of "Artefacts" but really it's just that this wasn't high enough. The more texels per unit, the more quality and storage usage the lightmaps use.

**Bounces and Samples**

Bounces increase how many radiant indirect bounces there are. This can DRASTICALLY affect bake time and quality. This is good at 2 or 3. If you are interested in bounced lighting and how baked raytracers work, you can find many videos on youtube and a few really golden articles on indirect lighting. Samples increase how many passes and quality checks are done on bounced lighting. This is good at 16-25.