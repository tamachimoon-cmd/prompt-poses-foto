# 704 — Identity lock + troca de pose (base)

Finalidade: mudar apenas a pose de uma foto existente sem alterar rosto, cabelo, roupa ou fundo.

Fórmula: lock de identidade + descrição espacial da nova pose + restrições.

## Prompt (copiar)

Using the uploaded photo as the only reference, keep the exact same person: same face shape, eyes, nose, mouth, skin tone, hairstyle and hair color, same body proportions, same clothes, same shoes and same background. Change only the pose. The person stands in relaxed contrapposto, weight on the right leg, left knee soft, hips slightly rotated, right hand resting on the hip bone, left arm hanging naturally, chin level, gaze direct to camera. Do not add objects, people or change lighting. Natural skin texture, sharp eyes, both hands complete with correct finger count.

## Por que funciona

Colocar o lock no começo e no fim reduz drift de identidade. Descrever peso, joelho, mãos e olhar em partes do corpo evita a IA inventar membros ou postura genérica.
