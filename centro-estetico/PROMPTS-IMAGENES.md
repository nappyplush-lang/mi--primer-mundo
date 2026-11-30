# Prompts para Open Generative AI

Guarda cada imagen en la carpeta `images/` con el nombre exacto. Mientras falten, la web muestra un recuadro beige con el nombre del archivo.

Estilo común: *soft natural light, warm beige and cream tones, editorial beauty photography, clean minimal background, high detail, 85mm*

| Archivo | Formato | Prompt |
|---|---|---|
| `hero.jpg` | vertical 4:5 | Portrait of a beautiful woman with glowing dewy skin, eyes closed, hand gently touching her neck, hair in a loose updo, bare shoulders, warm beige studio background, soft natural light, luxury skincare editorial |
| `about.jpg` | vertical 4:5 | Woman with long wavy brown hair looking at camera, hand touching her face, natural makeup, warm tan background, soft light, beauty editorial portrait |
| `servicio-cabello.jpg` | cuadrada 1:1 | Woman from the side with long glossy wavy brown hair, salon blowout, warm cream background, soft light |
| `servicio-unas.jpg` | cuadrada 1:1 | Close-up of elegant hands with glossy black manicure, nails art, cream background, soft light |
| `servicio-facial.jpg` | cuadrada 1:1 | Woman applying white facial mask, hair in a bun, spa, cream tones, soft light |
| `servicio-belleza.jpg` | cuadrada 1:1 | Close-up of a woman's face with perfectly shaped eyebrows and long lashes, natural makeup, warm beige tones |
| `antes.jpg` | horizontal 4:3 | Close-up portrait of a woman's face, tired dull skin with mild uneven texture and dark circles, no makeup, flat natural lighting, plain beige background |
| `despues.jpg` | horizontal 4:3 | **Misma persona y misma pose que `antes.jpg`** (usa la imagen anterior como referencia / img2img): radiant smooth glowing skin, fresh rested look, soft natural light, plain beige background |

Consejo: para antes/después genera primero `antes.jpg` y úsala como referencia (image-to-image) para `despues.jpg`, así la persona coincide.
