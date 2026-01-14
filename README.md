# CLEAN-PROMPT

A systematic, test-driven prompt template for AI-assisted codebase cleanup and reorganization.

## What This Is

CLEAN-PROMPT is a battle-tested prompt template that guides AI assistants (Claude, ChatGPT, etc.) through comprehensive repository cleanup. It transforms messy codebases into well-organized, maintainable projects through 8 structured phases.

**Based on real production cleanup:**
- Removed 1,580 lines of cruft
- Reorganized 20 components into scalable structure
- Eliminated 131 phantom dependencies
- Zero breaking changes
- Completed in ~2 hours with extensive testing

## The Problem

Every codebase accumulates technical debt:
- Flat directory structures that don't scale beyond 20 files
- Stray development files and empty directories cluttering the root
- Phantom dependencies (installed but not in package.json)
- Commented-out code and unclear logic
- Unused assets taking up space
- No clear organization pattern

Manual cleanup is time-consuming, error-prone, and risky. AI assistants can help—if you give them the right instructions.

## The Solution

CLEAN-PROMPT provides a comprehensive, test-driven cleanup methodology:

1. **Guides AI assistants** through systematic cleanup with clear, actionable instructions
2. **Maintains safety** with build verification after each phase and non-destructive archiving
3. **Scales to any project** with customizable phases and framework-agnostic approach
4. **Delivers measurable results** with proven metrics from real-world usage

Works with Claude, ChatGPT, or any AI coding assistant that can read files and make changes.

## Quick Start

**1. Copy the prompt template**

Open [`CLEAN-PROMPT.md`](./CLEAN-PROMPT.md) and copy the entire "COMPREHENSIVE REPOSITORY CLEANUP REQUEST" section.

**2. Customize the variables**

Replace the `[BRACKETED]` placeholders with your project details:
- `[PROJECT_TYPE]` → Your project type (e.g., "Next.js 15 app")
- `[FRAMEWORK/LANGUAGE]` → Specific tech stack (e.g., "Next.js 15 with TypeScript")
- `[MAIN_ISSUES]` → Your biggest pain points (e.g., "Flat component structure, unused images")

**3. Paste into your AI assistant**

Start a conversation with Claude, ChatGPT, or your preferred AI coding assistant and paste the customized prompt.

**Example:**
```
I want to clean up my Next.js repository using the CLEAN-PROMPT.md guidelines.
Please execute all 8 phases with testing after each phase.
```

**Time investment:** 1-3 hours for comprehensive cleanup
**Result:** Months of maintainability improvements

## The 8-Phase Approach

### Phase 1: Safe Deletions
Remove stray files, empty directories, and phantom dependencies. Build a clean foundation.

### Phase 2: Extract Incomplete Features
Identify and handle incomplete feature directories. Salvage valuable components, remove the rest.

### Phase 3: Structural Reorganization ⭐
Transform flat component structures into scalable, feature-based organization. **The most impactful phase.**

Typical structure:
```
components/
├── layout/          # Navigation, footer, scroll effects
├── modal/           # Modal content components
├── media/           # Images, video, media players
├── effects/         # Visual effects, animations
└── forms/           # Form components
```

### Phase 4: Asset Management
Archive unused images and assets. Keep public directories clean and organized.

### Phase 5: Code Quality Cleanup
Remove commented-out code, optimize config files, fix naming inconsistencies.

### Phase 6-7: Documentation Improvements
Add comprehensive inline documentation for complex logic and design decisions.

### Phase 8: Update Documentation Files
Ensure project documentation reflects the new architecture and cleanup changes.

---

**Each phase includes:**
- Clear action items in checklist format
- Build verification requirements (`npm run build` must pass)
- Git commit guidance (commit after each phase)
- Success criteria

See [`CLEAN-PROMPT.md`](./CLEAN-PROMPT.md) for complete details on all 8 phases.

## Real-World Results

Success metrics from the production cleanup that inspired this template:

| Metric | Result |
|--------|--------|
| **Files Changed** | 46 files |
| **Net LOC Change** | -1,580 lines (removed cruft) |
| **Phantom Packages Removed** | 131 dependencies |
| **Components Reorganized** | 20 components → feature folders |
| **Import Paths Updated** | 50+ successful updates |
| **Unused Assets Archived** | 12 images |
| **Breaking Changes** | 0 (zero) |
| **Build Time** | 1.4s (optimized) |
| **Clean Commits** | 5 logical commits |
| **Total Time** | ~2 hours with testing |

**Result:** A maintainable codebase ready to scale from 20 to 100+ components.

## Features

### Test-Driven Approach
Build verification after each phase catches import errors immediately. TypeScript integration ensures type safety throughout.

### Git-Friendly Workflow
Commit after each phase for granular history and easy rollback. Branch-based cleanup keeps main branch clean.

### Non-Destructive Safety
Archive unused assets instead of deleting. Maintain a safety net for easy restoration if needed.

### Framework-Agnostic
Works with Next.js, React, Vue, Angular, or any JavaScript/TypeScript project. Easily adaptable to other languages.

### Proven and Battle-Tested
Based on real production cleanup with measurable, reproducible outcomes.

## Usage Examples

### Full Cleanup (Recommended)
```
I want to clean up my Next.js repository using the CLEAN-PROMPT.md guidelines.
Please execute all 8 phases with testing after each phase.
```

### Targeted Cleanup
```
Follow CLEAN-PROMPT.md but skip Phase 2 (no incomplete features).
Focus on Phases 3 (reorganization) and 6-7 (documentation).
Test extensively after each phase.
```

### Quick Cleanup
```
Quick cleanup using CLEAN-PROMPT.md:
Execute Phases 1, 4, and 5 only (deletions, assets, code quality).
```

## Customization

Adapt CLEAN-PROMPT for your specific needs:

### Component Organization (Phase 3)
Change the folder structure to match your architecture:
- **Feature-based** (recommended): `layout/`, `modal/`, `media/`, `effects/`
- **Domain-based**: `user/`, `auth/`, `dashboard/`, `admin/`
- **Atomic design**: `atoms/`, `molecules/`, `organisms/`, `templates/`

### Testing Strategy
Adjust verification commands for your setup:
- `npm test` for test suites
- `npm run type-check` for TypeScript validation
- `npm run e2e` for end-to-end tests
- Custom validation scripts

### Phase Selection
Skip phases that don't apply to your project, or prioritize specific phases based on your biggest pain points.

See the [Customization Notes](./CLEAN-PROMPT.md#-customization-notes) section in CLEAN-PROMPT.md for detailed guidance.

## What to Expect

### Code Health Improvements
- Zero stray files and empty directories
- Feature-based component organization
- Unused assets archived (not permanently deleted)
- Complex logic documented inline
- Optimized configuration files

### Build Quality
- `npm run build` succeeds with zero errors
- TypeScript strict mode passes
- All routes accessible, all images load
- No console errors

### Measurable Outcomes
- **LOC Reduction:** Typically 1,000-2,000 lines removed
- **Dependencies:** 50-200 phantom packages eliminated
- **Organization:** Scalable architecture supporting 100+ components
- **Build Time:** Same or faster (often improved)
- **Maintainability:** Significantly improved developer experience

## Pro Tips

1. **Start with a git branch** - Easy rollback if needed
2. **Commit after each phase** - Granular history for easy debugging
3. **Test frequently** - Catch issues early before they compound
4. **Archive, don't delete** - Safety net for assets you might need
5. **Use TypeScript** - It catches ALL import errors automatically
6. **Be patient** - Thorough cleanup takes time but saves months of technical debt

## License

MIT License - See [LICENSE](./LICENSE) file for details.

---

**Built by engineers, for engineers.**

No fluff. No hype. Just systematic cleanup that works.
