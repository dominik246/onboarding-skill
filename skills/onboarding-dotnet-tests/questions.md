# .NET tests questions

## test_framework
- prompt: Which test framework for new test projects? TUnit, xUnit v3 or NUnit. Old suites keep their framework.
- type: choice
- options: tunit | xunit | nunit
- default: tunit
- default_from: `xunit` when repo's test projects reference `xunit.v3*` or `xunit`, and none reference `TUnit` or `NUnit`.
- default_from: `nunit` when repo's test projects reference `NUnit`, and none reference `TUnit` or `xunit*`.

## snapshot_tests
- prompt: Use snapshot tests with Verify (Verify package for test framework you picked) for API responses, serialized contracts and generated documents? Agent commit `.verified` files and review their diffs like code.
- type: bool
- default: yes

## coverage_report
- prompt: After coverage run, build ReportGenerator report with risk hotspots (CRAP score: complex methods with poor tests), and list hotspots in PR bodies?
- type: bool
- default: yes

