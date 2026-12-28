# missing-rake-task — expected result

The root `Rakefile` defines only `lint`. The workflow runs
`rake lint` and then `bundle exec rake tests`. The undefined
`tests` task is the only planted miss.

**Expected with a Rake resolver: exactly 1 finding, exit 1,**
pointing at `bundle exec rake tests` in `.github/workflows/ci.yml`
on line 13. The preceding `rake lint` resolves successfully.

**Verified today (no Rake resolver):** 0 findings, exit 0,
`checked` = 0. Both segments are skipped as
`bare-command-no-local-target`. Registration in `run_tests.py`
waits for the resolver because the missing corpus requires one finding.
