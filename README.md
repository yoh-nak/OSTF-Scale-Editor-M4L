# OSTF Scale Editor v1.0

**Visual Scale, Key & Mode Editor for Max for Live**

**Development status: Final Max for Live release — development continues in OSTF Studio.**

> [!IMPORTANT]
> **Development of OSTF Scale Editor for Max for Live has officially ended.**
>
> All future development of OSTF Scale Editor and its scale-related functionality will continue as part of **[OSTF Studio](https://github.com/yoh-nak/OSTF-Studio)**, the successor project for the OSTF music production ecosystem.
>
> OSTF Scale Editor v1.0 remains available as a free legacy device. No further Max for Live versions or feature updates are planned.
>
> **[Visit OSTF Studio on GitHub](https://github.com/yoh-nak/OSTF-Studio)** | **[OSTF Studio Releases & Downloads](https://github.com/yoh-nak/OSTF-Studio/releases)**

## ☕ Buy Me a Coffee — Support the Future of OSTF

**If you find OSTF Scale Editor useful, enjoy my free Max for Live devices, or would like to support the continued development of OSTF Studio and the Open Song Timeline Format, please consider supporting my work through Buy Me a Coffee.**

### [☕ BUY ME A COFFEE — Yohsuke Nakano](https://buymeacoffee.com/yohsukenak)

**https://buymeacoffee.com/yohsukenak**

OSTF Scale Editor is free, and contributions are entirely optional. Your support helps sustain independent software development, documentation, the evolution of the OSTF specifications, and the future of OSTF Studio.

**Every contribution, regardless of size, is greatly appreciated. Thank you for supporting independent music software development!**

---

## Development Transition: From Max for Live to OSTF Studio

### Why Max for Live development has ended

Max for Live provided a valuable environment for developing and exploring the original OSTF-compatible music tools. It made it possible to experiment with visual editing, chord and scale relationships, composition, arrangement, and playback within Ableton Live.

However, with the introduction of **OSTF 5.x and subsequent specifications**, the scope of the Open Song Timeline Format has expanded considerably. OSTF is evolving from a format for exchanging structured song information into a broader foundation for musical projects, production workflows, and collaborative editing.

The capabilities introduced by OSTF 5.x and later cannot be fully utilized within the existing Max for Live implementations. Continuing to extend a collection of separate Max for Live devices would introduce architectural, integration, performance, and maintenance constraints that are increasingly difficult to reconcile with the direction of OSTF.

In particular, the newer specifications and future production workflows call for tighter coordination between song structure, timelines, arrangements, musical data, takes, packaged project resources, playback, plugin integration, and other editing components. A dedicated software environment provides greater flexibility for developing these capabilities together.

This is a decision about the architecture and future direction of the OSTF project, rather than a criticism of Ableton Live or Max for Live as music production platforms.

### OSTF Studio is the successor project

**OSTF Studio** is a dedicated, AI-oriented digital audio workstation and music production environment built around the Open Song Timeline Format.

Rather than maintaining separate OSTF Max for Live devices indefinitely, future development will concentrate on an integrated environment where composition, scale editing, harmony, arrangement, MIDI and audio workflows, playback, and OSTF data management can work together.

Development objectives include:

- Broader support for OSTF 5.x and subsequent specifications
- Integrated editing of song structure, harmony, keys, modes, scales, and arrangements
- Advanced timeline and musical project management
- Support for more comprehensive musical data and packaged resources
- Integrated MIDI, audio, playback, and plugin workflows
- AI-assisted composition and arrangement tools
- Improved architectural flexibility, performance, and maintainability
- A unified environment for future OSTF-compatible tools

These are development objectives for OSTF Studio, not a claim that all features have already been implemented or that the legacy Max for Live device provides them. The availability of individual features depends on the OSTF Studio version.

### Follow OSTF Studio

- **GitHub repository:** [yoh-nak/OSTF-Studio](https://github.com/yoh-nak/OSTF-Studio)
- **Releases and downloads:** [OSTF Studio Releases](https://github.com/yoh-nak/OSTF-Studio/releases)
- **Development feedback:** [OSTF Studio Issues](https://github.com/yoh-nak/OSTF-Studio/issues)

For installation packages, supported platforms, development status, compatibility information, and release notes, please refer to the OSTF Studio repository and its Releases page.

### What this means for existing users

- OSTF Scale Editor v1.0 is the initial and final Max for Live release.
- Existing users can continue using the legacy device with compatible OSTF files.
- The existing repository remains a reference for the Max for Live edition.
- No further Max for Live feature development, compatibility updates, or maintenance releases are planned for this device.
- Full support for OSTF 5.x and subsequent specifications is not provided or guaranteed by this edition.
- Future scale editing and related functionality will be developed within OSTF Studio instead of a new Max for Live version.

**The OSTF project is not ending. Its development is continuing in a more flexible, integrated software environment.**

---

## Table of Contents

- [About OSTF Scale Editor](#about-ostf-scale-editor)
- [Main Features](#main-features)
- [How to Use](#how-to-use)
- [Musical Workflow Examples](#musical-workflow-examples)
- [OSTF Compatibility](#ostf-compatibility)
- [Requirements and Verification](#requirements-and-verification)
- [Design Philosophy](#design-philosophy)
- [Version History](#version-history)
- [Downloads and Related Projects](#downloads-and-related-projects)
- [Support Development](#support-development)
- [Author](#author)

## About OSTF Scale Editor

OSTF Scale Editor is a free Max for Live MIDI device designed to make editing scales, keys, modes, and performance scale assignments in **Open Song Timeline Format (OSTF)** files easier, faster, and more intuitive.

Instead of manually editing complex OSTF parameters, users can select chords, explore compatible scales, compare alternatives, visualize musical relationships, and apply scale assignments directly to their songs.

The device supports a wide range of musical genres, including Jazz, Pop, Rock, Blues, R&B, House, Techno, Trance, and other electronic and contemporary music styles.

**The primary purpose is OSTF editing.** Music theory analysis and intelligent scale recommendations are additional tools to support creative decisions, not replace them. The user remains responsible for choosing the musical result.

## Main Features

### Visual Scale Editing

- Edit scale assignments directly within OSTF songs.
- Select individual chords and assign scales.
- Work with song-wide, section-level, chord-level, and performance-related scale information.
- Visualize existing scale assignments across a song timeline.
- Review scale changes and their musical context.
- Explore alternative scales before applying changes.
- Apply selected scales without manually editing OSTF text.
- Preserve unrelated OSTF song information wherever possible.

### Direct Scale Assignment

A straightforward editing workflow:

1. Open an OSTF song.
2. Select a chord from the timeline.
3. Choose a scale from the available candidates.
4. Click **SET SCALE**.
5. Save the updated OSTF file.

Manual scale selection is supported independently of automatic recommendations. Users do not have to accept the scale that the analysis considers most compatible.

The editor is designed to protect existing assignments where possible and provides visual information about the selected editing range. Existing assignments, references, and overlapping ranges should be reviewed before applying changes that may affect other parts of the song.

### Chord Scale Analysis

Explore scales in relation to the selected chord.

Features include:

- Chord-tone compatibility analysis
- Identification of missing chord tones and potentially conflicting notes
- Available tension information and harmonic colors
- Scale-tone visualization
- Comparison of alternative scales
- Harmonic context analysis using neighboring chords
- Chord-scale relationship explanations
- Consideration of harmonic movement and resolution

Useful for Jazz harmony, Fusion, modal improvisation, and contemporary music production. Chord-scale analysis is particularly helpful when a musician wants to explore different melodic colors over individual harmonic events.

### Key & Mode Editing

Explore scales within the broader tonal context of a song.

- Analyze song-level tonal relationships.
- Compare scales against the current key.
- Explore major, minor, and modal options.
- Consider harmonic continuity across chord changes.
- Work with section-level tonal context.
- Support modal and non-functional harmonic approaches.
- Explore scale choices that remain consistent across several chords.

This is particularly useful for Pop, Rock, House, Techno, Trance, and other styles where maintaining a consistent tonal center can be more important than changing scales for every chord.

The root of a selected chord does not necessarily have to become the tonic of the scale used for that passage. The broader musical context and the intended tonal center can be equally important.

### Performance Scale Editing

Explore scales for musical performance and expression.

Supported concepts include:

- Melodic improvisation and solos
- Lead phrases
- Riffs
- Blues-oriented performance scales
- Major and minor pentatonic approaches
- Modal playing
- Performance-oriented scale colors and phrasing

Performance scale suggestions are distinguished from shared harmony assignments where appropriate. A scale chosen for a solo or lead phrase does not automatically have to redefine the harmonic foundation of the entire song.

### Genre-Aware Scale Recommendations

OSTF Scale Editor considers musical style when presenting scale alternatives. Different musical traditions may prioritize different aspects of harmony, melodic expression, and tonal continuity.

| Genre family | Typical musical considerations |
| --- | --- |
| Jazz / Fusion | Chord-scale relationships, available tensions, harmonic movement, and resolution |
| Pop / J-Pop | Song-key continuity, melodic consistency, and familiar tonal relationships |
| Rock / Metal | Riffs, power-chord ambiguity, modal colors, and tonal centers |
| Blues | Song-tonic Blues language, expressive note choices, and dominant harmony |
| R&B / Hip-Hop | Melodic color, pentatonic approaches, and expressive phrasing |
| House / Techno / Trance | Repeated patterns, sustained tonal centers, and modal continuity |
| Ambient | Harmonic atmosphere, modal colors, and extended tonal relationships |
| Reggae | Groove-oriented melodic and harmonic context |
| Electronic | Flexible tonal, modal, and repetitive musical structures |

These examples describe musical approaches rather than fixed definitions of each genre. Genre-aware recommendations help prioritize relevant alternatives, but they do not impose absolute rules of music theory.

### Scale Comparison and A/B Audition

Compare multiple scale candidates visually and musically.

- Side-by-side scale comparison
- Chord-tone and color-tone visualization
- Pitch-class comparison
- Visual keyboard display
- Musical-context comparison
- A/B audition support
- Genre-aware audition phrases

These tools help evaluate how different scales may affect the character of a passage. Audition results are intended to complement the visual analysis and the musician's own judgment.

### Scale Map Workspace

A visual workspace for understanding and managing scale assignments across an OSTF song.

- Timeline-based scale mapping
- Song, section, bar, and chord context
- Existing assignment visualization
- Range-based scale editing
- Assignment and overlap inspection
- Editing guidance and warnings
- Application of scales to intended ranges

The Scale Map is useful when a scale assignment should apply to more than one chord, or when existing scale data must be inspected before changing a specific musical passage.

### Automatic Scale Assignment — AUTO-SET SONG

The **AUTO-SET SONG** function can generate scale assignments across a song using musical context and genre-aware recommendations.

Automatic assignment considers factors such as:

- Chord relationships
- Key and mode context
- Genre
- Harmonic continuity
- Existing scale assignments
- Potential conflicts

Safeguards are intended to reduce unintended changes. Automatic results should still be reviewed, particularly in songs containing modulation, borrowed chords, ambiguous harmony, unusual chord voicings, or deliberately unconventional note choices.

Manual editing remains available whenever artistic preference differs from the recommendations.

### OSTF File Management

- Open OSTF files
- Save edited OSTF files
- Save As
- Undo / Redo
- OSTF text view
- Visual editing view
- Assignment inspection
- Separate editor window and device-view Open button
- Preservation of unrelated song data wherever possible

The editor is designed to work with existing OSTF compositions rather than rebuild the song from scratch. It is focused on scale-related information and is not intended to replace a general-purpose OSTF project editor.

---

## How to Use

### 1. Load the Device

Place `OSTF_Scale_Editor_v1.0.amxd` on a MIDI track in Ableton Live.

The editor is designed to open in a separate window. The device view also provides an **Open** button for accessing the editor.

### 2. Open an OSTF File

Click **Open** in the editor and select a compatible OSTF song file.

The editor displays the song structure, chord timeline, and available scale information. Inspect any existing key, mode, and scale assignments before editing.

### 3. Select a Chord

Choose the chord you want to edit from the left-side timeline. Review its current assignment and surrounding harmonic context.

### 4. Choose a Scale

Review the available scales in the comparison area. Explore the Chord Scale, Key & Mode, and Performance workspaces as appropriate for the musical passage.

You can use the analysis and recommendation features as references or select a scale based on your own musical preference. Use the visual keyboard and audition features to compare alternatives where helpful.

### 5. Apply the Scale

Click **SET SCALE** to assign the selected scale to the chosen chord.

For larger editing operations, use the Scale Map workspace and its range controls. Check the intended editing range and any existing overlapping assignments before applying changes.

### 6. Review and Save Your Changes

Use **Save** or **Save As** to keep the edited OSTF song. Review the resulting assignments and use Undo / Redo as appropriate.

For important projects, keep a backup of the original OSTF file. This is especially important when editing files created with a different OSTF specification version or another OSTF-compatible application.

---

## Musical Workflow Examples

### Example 1 — A Stable Song Key

Consider the progression `G – D/F# – Em – C` in G major.

A musician may prefer to retain G Ionian as the broader melodic framework rather than assign a separate chord-root scale to each harmony. The D/F# chord can be understood within the existing G-major context.

Use Key & Mode editing and manual scale selection to explore this approach.

### Example 2 — Modal Continuity

Consider the progression `Am – F – C – G`.

If A is the intended tonal center, A Aeolian is a possible common scale framework for the progression. It is not necessary to assign four unrelated scales simply because there are four chords.

This approach can be especially useful for electronic music, Pop, Rock, and other styles where repeated progressions establish a stable tonal center.

### Example 3 — Chord-Specific Harmonic Colors

For a Jazz or Fusion passage, the musician may instead want to explore different scale candidates for individual chords, comparing available tensions and potential conflicts.

Use Chord Scale analysis and A/B audition to explore these choices. Consider the neighboring harmony and the intended resolution before making a final assignment.

### Example 4 — A Performance Scale for a Lead or Solo

A lead melody or improvisation may benefit from a pentatonic, Blues-oriented, or modal approach even when the underlying song has a broader shared harmonic assignment.

Use Performance Scale editing to explore expressive alternatives without unnecessarily redefining the entire harmonic context.

These examples illustrate possible workflows. They are not mandatory musical rules or guarantees of a particular analytical result.

---

## OSTF Compatibility

OSTF Scale Editor was designed for OSTF-based songwriting and arrangement workflows alongside other specialized OSTF Max for Live devices:

| Legacy device | Primary focus |
| --- | --- |
| OSTF Composer | Harmony, chord progressions, and voicing |
| OSTF Song Writer | Melody and lyrics |
| OSTF Drum Arranger | Drum arrangement |
| OSTF Bass Arranger | Bass arrangement |
| OSTF Sequence Arranger | MIDI sequences |
| OSTF Editor | Comparison, merging, and song-data management |
| OSTF Player | Playback and visualization |
| OSTF Scale Editor | Scales, keys, modes, and performance scale assignments |

The device focuses on scale-related information while preserving unrelated OSTF song data wherever possible.

Compatibility with newer OSTF versions may be limited to supported fields and operations. OSTF 4.2 content should be treated as read-only unless explicitly supported by the editor.

> [!WARNING]
> **Full compatibility with OSTF 5.x and subsequent specifications is not provided or guaranteed by OSTF Scale Editor v1.0.** The ability to open or display data from a newer file does not establish that all fields, references, packaged resources, or other information can be safely edited and saved. Use OSTF Studio for ongoing development and newer-specification workflows, and consult its version-specific compatibility information.

### Open Song Timeline Format and Application Independence

OSTF is intended to evolve independently of any one DAW or software implementation. The existence of a field or capability in the OSTF specification does not mean that every OSTF-compatible application implements it.

The legacy Max for Live device and OSTF Studio should therefore be regarded as separate software implementations with their own supported feature sets. The transition to OSTF Studio provides a path for continued development without restricting the future of the format to the architecture of Max for Live.

---

## Requirements and Verification

- Ableton Live with Max for Live
- A compatible Max environment
- A MIDI track for device placement
- A compatible OSTF song file for editing

The device is distributed as an `.amxd` Max for Live MIDI device. Windows is the primary development environment.

Development and structural checks have been performed against the Max for Live device file. Full Ableton Live runtime verification has not been completed, and macOS compatibility has not been independently verified.

Musical recommendations are suggestions rather than guarantees. Backups and manual review are recommended for important editing operations.

As this is the final Max for Live release, future changes to Ableton Live, Max, operating systems, and the OSTF specifications may introduce compatibility issues that will not be addressed in this legacy edition.

---

## Design Philosophy

### 1. Editing First

The main purpose is to simplify and improve OSTF scale-data editing. Analysis and recommendations are secondary to direct user control.

### 2. Musical Flexibility

Different musical styles require different approaches to scale selection. Jazz chord-scale theory is useful, but it should not be imposed on every genre. Modal, tonal, riff-oriented, and performance-oriented approaches should remain available according to musical intent.

### 3. Non-Destructive Workflow

Scale editing should preserve existing compositions, notes, lyrics, tracks, and unrelated musical information whenever possible. This is a design objective rather than a guarantee of lossless editing for every file or specification version.

### 4. Visual Understanding

Complex scale relationships should be easier to inspect through the timeline, scale comparisons, pitch-class information, the visual keyboard, and audition workflows.

### 5. User Control

Automatic recommendations should support musical decisions rather than dictate them. The musician remains in control of the final scale assignment.

The goal is to make sophisticated OSTF editing accessible without sacrificing musical flexibility. These principles continue to inform the direction of OSTF Studio.

---

## Version History

### v1.0 — Initial and Final Max for Live Release

- Visual scale editor
- Direct SET SCALE workflow
- Chord Scale analysis
- Key & Mode editing
- Performance scale guidance
- Genre-aware recommendations
- Scale comparison and A/B audition
- Visual keyboard and pitch-class comparison
- Scale Map workspace
- Automatic song-scale assignment (AUTO-SET SONG)
- OSTF file management
- Undo / Redo
- OSTF text and visual editing views
- Separate editor window

**Development status:** Max for Live development has officially ended. All future development of this OSTF functionality will continue through OSTF Studio. No v1.1, v2.0, or other future Max for Live release is planned for this device.

---

## Downloads and Related Projects

| Project | Link |
| --- | --- |
| OSTF Scale Editor for Max for Live — legacy repository | [GitHub](https://github.com/yoh-nak/OSTF-Scale-Editor-M4L) |
| **OSTF Studio — successor project** | **[GitHub](https://github.com/yoh-nak/OSTF-Studio)** |
| **OSTF Studio — installers and release information** | **[Releases & Downloads](https://github.com/yoh-nak/OSTF-Studio/releases)** |
| Developer and related projects | [Yohsuke Nakano on GitHub](https://github.com/yoh-nak) |

The original Max for Live device remains available for users who wish to continue working with its supported OSTF features. Users interested in the ongoing development of OSTF should follow the OSTF Studio repository.

### Feedback and Development Requests

The legacy repository may remain useful for documenting historical issues and implementation details. However, new feature requests and ongoing development feedback concerning scale editing and the future OSTF ecosystem should be directed to the [OSTF Studio issue tracker](https://github.com/yoh-nak/OSTF-Studio/issues), where relevant to that project.

No commitment to further Max for Live fixes or updates is implied.

---

## Support Development

# [☕ BUY ME A COFFEE](https://buymeacoffee.com/yohsukenak)

**Support Yohsuke Nakano, OSTF Studio, and the future of the Open Song Timeline Format.**

### [https://buymeacoffee.com/yohsukenak](https://buymeacoffee.com/yohsukenak)

OSTF Scale Editor has been developed and shared for free to support open music creation tools and the OSTF ecosystem.

If this device has helped your music production, if you have enjoyed any of my free Max for Live devices, or if you believe in the potential of OSTF as an open musical data format, please consider supporting my continued work.

Your contributions help sustain:

- Continued development of OSTF Studio
- Research, design, and evolution of the open OSTF specifications
- Advanced composition, arrangement, harmony, and scale-editing tools
- AI-assisted music production workflows
- Documentation, examples, and reference implementations
- Compatibility work and ongoing independent software development

Contributions are entirely optional. Support is directed toward the ongoing OSTF project and future development, rather than a promise of new updates to the discontinued Max for Live edition.

**Every coffee helps support the time and effort required to develop independent music software. Thank you for being part of the OSTF journey!**

---

## Author

**Yohsuke Nakano**

- GitHub: [yoh-nak](https://github.com/yoh-nak)
- OSTF Studio: [yoh-nak/OSTF-Studio](https://github.com/yoh-nak/OSTF-Studio)
- Buy Me a Coffee: [yohsukenak](https://buymeacoffee.com/yohsukenak)

OSTF Scale Editor is part of the Open Song Timeline Format ecosystem.

Thank you to everyone who has downloaded, used, explored, and supported the original OSTF Max for Live devices.

---

**OSTF Scale Editor v1.0 — Visual, flexible, and intuitive scale editing for Open Song Timeline Format.**

**Max for Live development has ended. The future of OSTF continues with [OSTF Studio](https://github.com/yoh-nak/OSTF-Studio).**
