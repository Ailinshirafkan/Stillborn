# Technical Architecture

**Status:** Preliminary; implementation architecture not approved.

## Confirmed
- Engine: Unreal Engine 5.
- Target: PC.
- Camera: third-person.
- Visual approach: stylized 3D.

## Pending decisions
- Exact Unreal Engine version.
- C++ and Blueprint responsibilities.
- Enhanced Input setup.
- Gameplay Ability System use or no use.
- Save architecture.
- AI approach.
- Data-driven content strategy.
- Plugin allowlist.
- Build and test automation.
- Minimum and recommended hardware.

## Constraints
- Do not add plugins before documenting the need, license, maintenance status, and platform impact.
- Prefer built-in Unreal features until a concrete requirement justifies dependencies.
- Keep gameplay systems testable and loosely coupled where practical.
- Profile representative scenes before committing to expensive rendering features.

## Next technical milestone
After hardware review and version selection, create a clean third-person test project and verify editor stability, source control, packaging, and a repeatable build.
