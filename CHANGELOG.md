# Change Log

## [0.2.1 Unreleased] - yyyy-mm-dd
 
### Added
 
### Changed
- dependencies: updated `torch` to `>=2.0.0` instead of `~=2.2.0`.

### Fixed
- Update `GrammarConstrainedLogitsProcessor.mask_logits` to return a modified copy of the logits instead of modifying the input logits in place. This way `scores` and `logits` are two different tensors.

## [0.2.0] - 2024-02-29
 
### Added
- **Support for Unicode(multilingual) grammars**

### Changed
 
### Fixed