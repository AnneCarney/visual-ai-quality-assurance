# Visual AI Quality Assurance

**A framework for ensuring AI-generated imagery accurately represents real products using CAD constraints and specification grounding.**

Generative image and video tools produce beautiful output at unprecedented scale. They also produce product visuals that look right, feel right, and are technically wrong — wrong number of bolts, impossible proportions, fictional configurations, materials that don't exist in the real catalog.

For consumer content, "close enough" is often fine. For product marketing, engineering communication, customer-facing sales collateral, and interactive experiences, "close enough" is a compliance incident waiting to happen. This framework defines how to bridge creative AI output with real product truth.

---

## The Core Problem

AI image and video models are trained on visual plausibility. They are not trained on your product specs. They will confidently generate:

- Vehicles with the wrong wheelbase and body proportions
- Machines with decorative parts that don't exist on the real unit
- Furniture in materials that aren't offered in that configuration
- Appliances with control layouts from three product generations ago
- Industrial equipment in color schemes that violate regulatory marking standards

Each of these is a marketing-acceptable output and an engineering-rejected one. The work is bridging the gap.

---

## The Five Layers

### Layer 1: Product Truth Definition

Before generating anything, define truth.

- **Specification sources.** The canonical spec sheet, dimensional drawings, material lists, color and finish codes, configuration options, revision history. These are the ground truth every generated asset must align with.
- **Bounding box system.** For every product, define acceptable geometric constraints: length, width, height, wheelbase, key feature positions, proportional ratios. Any generated asset that falls outside the bounding box fails QA, regardless of how good it looks.
- **Configuration registry.** Not every product ships in every combination. An explicit registry of valid configurations (color × trim × feature set) prevents generation of SKUs that cannot be ordered.
- **Material and finish truth.** The exact palette, texture characteristics, and sheen properties of each real material. Generic AI "leather" isn't the same as your actual upholstery supplier's material. The difference matters.

### Layer 2: CAD-to-AI Bridge

This is where the framework earns its keep. The engineering source of truth (CAD models, BIM data, engineering drawings) must inform the generative pipeline.

- **Geometry mapping.** Extract key dimensions, proportions, and feature positions from CAD and translate them into generation constraints — prompt tokens, ControlNet inputs, reference geometry, or composition masks depending on the toolchain.
- **Configuration validation.** Before an asset is generated, validate the requested configuration against the CAD-backed registry. Prevent invalid combinations at the spec layer, not the review layer.
- **Material accuracy.** Reference images of actual production materials, not stock material libraries, form the basis for material prompting and post-generation evaluation.
- **Scale and proportion guardrails.** Derived from CAD, encoded in the generation pipeline, checked automatically on output.

### Layer 3: Generation and Validation Workflow

The operational loop from prompt to approved asset.

**Pre-generation constraints:**
- Configuration request validated against registry
- Prompt assembled from product truth data, not free-form description
- Generation parameters (aspect ratio, composition, reference imagery) set by the workflow, not the operator
- Model selection appropriate to the asset type (still hero image ≠ technical orthographic ≠ lifestyle scene)

**Validation checklist:**
- Does the output fall within the product's bounding box?
- Do key features appear in the correct positions and at the correct scale relative to each other?
- Is the configuration shown valid (color × trim × options)?
- Are materials rendered consistently with real specifications?
- Is the surrounding context (environment, accessories, companion items) plausible and approved?
- Are regulatory and safety markings present and correct?

**Post-generation tagging:**
- Every approved asset is tagged with product ID, configuration, generation parameters, approval status, approval date, and approver. This metadata is what makes the asset library searchable, auditable, and reusable.

### Layer 4: Animation and Video QA

Motion introduces additional failure modes that static QA cannot catch.

- **Motion constraints.** Products don't move arbitrarily. Wheels rotate in a direction consistent with travel. Doors open within their defined arc. Articulating parts move within kinematic limits. These constraints derive from CAD and must govern motion generation.
- **Temporal accuracy.** Across frames, the product must remain the same product — same dimensions, same configuration, same materials. Frame-to-frame drift (model changing slightly each frame) is a common generative failure that static review misses entirely. Checks must look at sequences, not samples.
- **Environmental plausibility.** If the product is shown in use, the environment must match the use case. A construction machine on a pristine showroom floor, or a consumer appliance in an impossible kitchen, breaks credibility faster than any geometry error.
- **Sound design awareness.** For video, accompanying audio must be consistent with the product's real behavior. Silent generation combined with stock SFX is a common source of subtle-but-jarring errors.

### Layer 5: AR and Interactive Visual QA

Interactive experiences add the hardest QA dimension: the user can look at the product from any angle, at any scale.

- **Scale accuracy.** In AR, a product shown at the wrong scale is immediately obvious and trust-destroying. Placement must reference real-world anchoring and product-defined size.
- **Multi-angle consistency.** Any 3D representation must hold up under inspection from angles the creator didn't anticipate. Details hidden in hero-angle renders become visible when users rotate the model freely.
- **Delivery architecture.**
  - **File types.** Format strategy per use case (USDZ for iOS AR, GLB for web, FBX for pipeline work, proprietary formats for high-end configurators).
  - **Metadata.** Every 3D asset embeds product ID, configuration, version, and approval status.
  - **QR integration.** Physical-to-digital bridges (QR codes on packaging, on vehicles, in-store) that surface the correct 3D model for the correct product instance. Wrong model on right product is a worse failure than no model at all.

---

## Building a Visual QA Library

The long-term output of this framework is not a single approved asset. It is a growing, structured library of validated visual assets tied to product truth.

- **Versioned by product revision.** When the product changes, the library knows. Old assets get flagged for review, not silently reused.
- **Tagged by configuration.** A specific color / trim / feature combination returns the right asset, not a "close enough" one.
- **Licensed and rights-tracked.** Generation source, model version, and usage rights are recorded. Enterprise use of AI-generated imagery without this metadata is a legal risk.
- **Performance-measured.** Which assets drive conversion, engagement, or comprehension? The library learns from its own usage.

Over 12–24 months, a disciplined library becomes one of the most valuable assets the marketing organization owns. It is also one of the hardest to build after the fact.

---

## Tools and Stack

No endorsement implied — this is a map of where each tool fits in the pipeline.

- **Still image generation:** Midjourney, DALL-E, Flux, Imagen, Ideogram
- **Video generation:** Runway, Kling, Sora, Veo, Pika
- **3D asset work:** Blender, Unity, Unreal Engine, Cinema 4D
- **CAD sources:** SolidWorks, CATIA, Rhino, Revit, Fusion 360 (exports to the generative layer)
- **ControlNet and conditioning tooling:** varies by model and host platform
- **Asset management:** DAM platforms with custom metadata schemas aligned to the product truth layer
- **AR delivery:** USDZ / GLB via native platform viewers and web-based configurators

The specific tools matter less than the discipline of connecting them to product truth. A team using any of these without the five-layer framework will produce beautiful, plausible, wrong content. A team using any of them with the framework will produce output that scales creative velocity **and** holds up to engineering review.

---

## What This Framework Is Not

- Not a replacement for professional product photography — it is an extension of it.
- Not a license to generate first and validate later. Validation constraints are pre-generation, not post.
- Not a tool recommendation. The tools evolve quarterly. The framework is meant to outlast them.
- Not a green light for publishing AI-generated imagery without human review. Automation assists judgment; it does not replace it.

---

## License

MIT

---

*Built from hands-on experience bridging generative AI pipelines with engineering and product truth. Framework is industry-agnostic.*
