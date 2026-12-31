# Kaze Type-S — Vehicle 01

**Class:** Tier 1 FWD hot hatch  
**Body:** Five-door compact hatchback  
**Target length:** 4.56 m  
**Target width:** 1.82 m  
**Coordinate system:** +Z forward, +Y up; tire contact plane at Y=0

## Exterior identity

Create an original, sharp modern compact hatch with a low planted stance, short front overhang, sculpted side surfaces, and a compact rear hatch. The design must not reproduce any real manufacturer's signature grille, lamp arrangement, badge, or body detail.

- Angular, original twin-element headlight assemblies.
- Distinctive thin C-shaped rear lamp signatures.
- Sculpted lower side vents and subtle louvers.
- Five-door greenhouse with a clear rear door cutline.
- Pronounced but believable wheel arches.
- Front lower intake and splitter with clean geometric surfacing.
- Rear diffuser with vertical fins and twin center exhaust outlets.
- High-mounted pillar-supported rear wing, separate removable node named `Wing0`.

## Required scene nodes / material groups

- `Kaze_Type-S_ROOT`
- `BodyPaint`
- `Window` — tinted transparent glass
- `WheelRim` — metallic
- `Tire` — matte rubber, separate from rims
- `Caliper`
- `Headlight`
- `Taillight`
- `Trim`
- `Exhaust`
- `Wing0` — removable stock spoiler

## Technical targets

- GLB export, real-world meter scale.
- Consistent outward-facing normals; no inverted body/roof/glass faces.
- No DoubleSide workaround for incorrect normals.
- Aim for 15,000–35,000 triangles for the complete vehicle.
- Use one mesh per material where practical to reduce draw calls.
- Textures no larger than 1024 px; opaque diffuse maps may use JPG/WebP, normal maps should be lossless PNG.
- No badges, license text, decals, or sponsor marks on paint textures.

## Validation checklist

- [ ] Confirm overall length is 4.56 m and wheel contact plane is Y=0.
- [ ] Confirm forward axis is +Z and up axis is +Y.
- [ ] Inspect normals on body, roof, and glass.
- [ ] Confirm tires and rims are separate objects/materials.
- [ ] Confirm `Wing0` can be hidden/removed independently.
- [ ] Check triangle count and GLB size.
- [ ] Test import and material appearance in the target game engine.
