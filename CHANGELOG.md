# Changelog

Note: This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.5] 2026-12-23

### Added

- Added the `--list-machines` option to `epilog_print_api_runner`. It prints every machine type as JSON: its `--machine-type` name, its id, its bed size in inches, the laser types it supports, and whether it allows dual-source jobs and air assist.
- Added `list_machines` to the C++ library. It returns the same machine list as `epilog_print_api_runner --list-machines`, as `CMachineInfo` structs. Free the list with `free_c_machine_info_list`.

### Changed

- Improved the performance of laser side offsets (`laser_side`).

### Fixed

- Fixed bugs in laser side offsets, clip paths, and white-fill knockouts.
- Laser side offsets with miter joins no longer make long spikes at extremely sharp corners (under about 1.15°). Those corners are beveled instead.
- Vector processes no longer drop or cut short paths whose `clip-path` should keep them. This affected clip paths whose shapes have their own `transform` (common in SVGs converted from PDF), clip paths with a `transform` or `clipPathUnits="objectBoundingBox"`, clip paths that are themselves clipped, and clipped jobs with a custom `svg_origin`.
- Zing engrave processes now move the table to each process's own `focus`. Previously the table moved only for the first engrave process, and in a job with a single process it didn't return to the focused position after the job.
- Zing vector and hatch processes now move the table to each process's own `focus`, including negative values. Previously the table moved only for the first one, and a negative `focus` was ignored.
- Zing jobs with `autofocus` set to `false` no longer move the table 0.001".
- Engrave `focus` and `thickness` values are now rounded to the nearest 0.001" (0.01" on a Fibermark), as vector ones are, instead of rounded toward zero.
- Engrave processes that follow a vector process in the same job are no longer distorted.

## [1.4.4] 2026-11-20

### Added

- Windows `.dll` and `.exe` files now include version information (company, product, description and version), shown in their file properties.
- Now includes Linux Arm64 builds of the executables and C++ library, in the `linux-arm64` folders.

### Fixed

- `air_assist` now defaults to `false` when omitted on machines that support air assist, as the documentation describes, instead of leaving air assist in the state set by the previous process.
- `air_assist` is now applied to hatch processes on Fusion and Legend (Helix, Mini, Ext) machines, which previously ignored it.
- The `air_assist` documentation now lists the Ascent machines (`ascent12`, `ascent24`, `ascent36`), which already supported it.
- The C++ library documentation now gives the correct Linux requirement, glibc 2.34 or later (such as Ubuntu 22.04), instead of Ubuntu 20.04.
- Windows `.dll` and `.exe` files are now code signed, so Windows Smart App Control no longer blocks them with a "Bad Image" error (`0xc0e90002`).

## [1.4.3] 2026-09-02

### Added

- Added a `--no-file-output` option to `epilog_print_api_runner` to skip writing the generated print data to a file entirely. Conflicts with `-o`/`--output-path`.

### Fixed

- `epilog_print_api_runner` no longer crashes with an invalid-UTF-8 error when given a UTF-16 encoded svg or settings file, which some editors save by default.
- `epilog_print_api_runner` no longer skips transmitting already-generated print data to `--ip-addr` when saving the print file locally fails.
- `inside_out` vector sorting no longer cuts a shape's outer boundary before an inner path whose endpoints touch that boundary exactly (rather than sitting strictly inside it); the inner path is now correctly cut first.
- Svg text and element ids containing characters that XML reserves, such as the `&` in `&amp;`, no longer cause print file generation to fail.

## [1.4.2] 2026-06-29

### Fixed

- `autofocus` parameter now works correctly for Legend machines (Helix, Mini, Ext), instructing the machine to perform a plunger focus at the start of the job when set to `true`.

## [1.4.1] 2026-04-03

### Fixed

- `laser_type` instruction is now always output in the print file for every process in a job even if it is omitted on machines that can only have a single `laser_type`. This circumvents an issue found in some firmware versions.

## [1.4.0] 2026-03-16

### Added

- Added the following machine types:
  - Fusion Ascent 12 (`ascent12`)
  - Fusion Ascent 24 (`ascent24`)
  - Fusion Ascent 36 (`ascent36`)
- Absolute units are now available for some process settings.
  - **[IMPORTANT]** As of firmware 1.1.4.0, there are known bugs with this that will prevent jobs from working as expected. These issues will be resolved in future firmware releases.
  - Speed can now be specified in absolute units of `mm/s`, `cm/s`, or `in/s`.
  - Frequency can now be specified in absolute units of `Hz`, `kHz`, or `MHz`.
  - Waveform can now be specified in absolute units of `ns`.

### Fixed

- `grayscale_3d` dithering now throws a validation error when used with fiber laser machines or processes because 3D jobs are not supported when using fiber lasers.

## [1.3.0] 2025-11-12

### Added

- Now includes Windows Arm64, macOS Arm64, and macOS x64 builds for the executables and C++ library.
- Added `README.md` files in the svg/json example folders to provide a more in-depth understanding of how to use the examples.
- Added advanced job settings and advanced process settings svg/json examples to assist users in creating more complex jobs.
  - Advanced job features: custom autofocus plunger location, job alignment, SVG origin, and rotary.
  - Advanced process features: process filter, 3D engraving, stamp engraving, vector sorting.
  - Single process examples.
- A new dithering type `brighten` has been added which behaves similar to `standard`, but increases the overall brightness.

### Changed

- Updated settings in example json files to be more useful.
  - Settings have been tailored to mark on anodized aluminum.
  - Optimal engrave/mark quality is not guaranteed since the PrintAPI does not have knowledge of the laser system's characteristics.

### Fixed

- Fixed error for jobs that only have a thin horizontal or vertical line.
  - Previously, these jobs would return an error when trying to render the thumbnails.
  - This was only an issue when sending to machines that use the processes generator.
- Fixed output of hatch jobs with `isolate_shapes` enabled where in rare cases, the output would contain two shapes that overlap where there should be a gap instead.
- Fixed engrave operations which caused incorrect positioning and incorrect masking.
- Using an image as a mask no longer causes an error to be thrown complaining that it encountered an unexpected namespace of xlink.

## [1.2.1] 2025-07-28

### Added

- Custom autofocus plunger location is now available for the following machine types:
  - Fusion Pro 24 (`pro24`)
  - Fusion Pro 32 (`pro32`)
  - Fusion Pro 36 (`pro36`)
  - Fusion Pro 48 (`pro48`)
  - Fusion Edge 12 (`edge12`)
  - Fusion Edge 23 (`edge24`)
  - Fusion Edge 36 (`edge36`)
  - Fusion Maker 12 (`maker12`)
  - Fusion Maker 24 (`maker24`)
  - Fusion Maker 36 (`maker36`)
- More CSS `image-rendering` types are now supported.
  - The following options can now be used: `smooth`, `high-quality`, `pixelated`, `crisp-edges`.
  - In previous versions, only `optimizeSpeed` and `optimizeQuality` were valid. These options can still be used.
  - Note: `optimizeSpeed`, `pixelated`, and `crisp-edges` behave the same.
  - Note: `optimizeQuality` and `high-quality` behave the same.
  - Within a svg file, it would be used as such:
  ```svg
  <image style="image-rendering:high-quality" ... />
  ```

### Changed

- Updated the documentation for using the `epilog_print_api_runner` and `epilog_print_file_transmitter` through wasmtime to show how to enable network capabilities.
  - This is required to allow those executables to send print files to the laser engraver.

### Fixed

- Fixed bug where jobs with a `svg_origin` other than `none` (which is the default if not specified) might return an error.
- An error is returned when `grayscale_3d` is set as the `dithering` type for a G2 (`g2`) or Fusion Galvo G100 (`g100_4x4`, `g100_6x6`) machine since neither of these support 3D or stamp engravings.
- An error is returned when `plunger` is set as the `autofocus` type for Fusion Galvo G100 (`g100_4x4`, `g100_6x6`) machines since galvos do not have an autofocus plunger.
  - Some of the older machines have autofocus plungers, but those are not enabled through the print file like they are with the new machines that use the processes generator.
- Improved dithering quality. Some jobs had noticeable artifacts on the edges of the artwork. This is no longer the case.
- Fixed invalid LDP acknowledgements errors for the following machine types:
  - Helix 24 (`helix24`)
  - Mini 18 (`mini18`)
  - Mini 24 (`mini24`)
  - EXT 36 (`ext36`)
- Engrave processes with `image_mask` or `path_mask` operations now have the correct output.
- Frequency range for original Fusion models (see list below) had incorrect frequency bounds on engrave processes. Previously, the bounds incorrectly matched that of the legacy machines which take values in Hertz instead of percentages. The frequency range for these Fusion machines has been changed to be between `1` and `100` as stated in the documentation. This is the full list of machines affected:
  - Fusion 32 M2 (`fusion32_m2`)
  - Fusion 40 M2 (`fusion40_m2`)
  - Fusion 32 (`fusion32`)
  - Fusion 32 Fibermark (`fusion32_fibermark`)
  - Fusion 40 (`fusion40`)
- Fixed documentation for `job_alignment` which had incorrect formatting in the examples.
- The `job_alignment` `offset` parameter can now take string values with units like the documentation states.

## [1.2.0] 2025-03-03

### Added

- Print file generation and transmission for the following machine types:
  - Galvo G2 (`g2`)
  - Fusion 32 M2 (`fusion32_m2`)
  - Fusion 40 M2 (`fusion40_m2`)
  - Fusion 32 (`fusion32`)
  - Fusion 32 Fibermark (`fusion32_fibermark`)
  - Fusion 40 (`fusion40`)
  - Fibermark 24 (`fibermark24`)
  - Fibermark 24 S2 (`fibermark24_s2`)
  - Zing 16 (`zing16`)
  - Zing 24 (`zing24`)
  - Helix 24 (`helix24`)
  - Mini 18 (`mini18`)
  - Mini 24 (`mini24`)
  - EXT 36 (`ext36`)
- Added `grayscale_3d` as an option for engrave `dithering`.
  - This is equivalent to the 3D job mode seen in the Software Suite but can be set separately for each individual engrave process.
  - Unlike other dithering options, this does not convert the output to black and white pixels. Instead, the engrave output is kept as grayscale which causes the generated print file to be larger but also allows for depth-map engravings.
- Added `operations` as an option for engrave processes.
  - This is available for all machine types except the Galvo G2 (`g2`) since that machine does not have engrave processes.
  - This allows for image operations that occur before the dithering stage.
  - These can be combined to be the equivalent of Epilog's stamp job mode seen in the Software Suite but can be set separately for each individual engrave process..
- Added `laser_side` as an option for vector processes.
  - This is available for all machine types.
  - This enables kerf offset to account for the width of the laser, thus allowing for extremely accurate cutting.
- Added the `epilog_defaults` as an option for `generic_font_families`.
  - These font families are packaged with the PrintAPI and are always available for text artwork.
  - This ensures that artwork with text can always be rendered without errors by substituting a packaged font family if a font in the artwork wasn't specified or found.
  - Fonts: Baskervville, Inter Tight, Great Vibes, Kings, DM Mono.

### Changed

- Improved the isolate-shapes algorithm in hatch processes.
  - When `isolate_shapes` is `true`, shapes contained within shapes (ex. a circle contained inside of a ring), are combined and hatched together. This will decrease runtimes for that scenario.
  - There is no change in behavior when `isolate_shapes` is `false`.
- Improved performance of engrave processes by using multiple threads to render.
  - The increase in performance is dependent on the capabilities of the computer running the PrintAPI.

### Fixed

- Fixed isolate-shapes algorithm.
  - The isolate shapes algorithm would sometimes hatch insides the holes of shapes when that hole contained another shape.
- Fixed subtraction of white objects overlaying objects in vector processes.
  - Vector objects that are under objects with white fill subtract the area of the white fill to more closely match what is seen visually. However, the result of this subtraction sometimes produced vastly incorrect results with stray lines between different segments of the original path.

## [1.0.3] Initial Release - 2024-09-16

### Added

- Print file generation and transmission for the following machine types:
  - Fusion Pro 24 (`pro24`)
  - Fusion Pro 32 (`pro32`)
  - Fusion Pro 36 (`pro36`)
  - Fusion Pro 48 (`pro48`)
  - Fusion Edge 12 (`edge12`)
  - Fusion Edge 23 (`edge24`)
  - Fusion Edge 36 (`edge36`)
  - Fusion Maker 12 (`maker12`)
  - Fusion Maker 24 (`maker24`)
  - Fusion Maker 36 (`maker36`)
  - Fusion Galvo G100 (`g100_4x4`, `g100_6x6`)
- C++ Library
  - Windows, Linux
- Epilog PrintAPI Runner (Executable)
  - Windows, Linux, Wasi
- Epilog Print File Transmitter (Executable)
  - Windows, Linux, Wasi
- Schema file for reference
- Svg and json file examples
- Documentation for all components.
