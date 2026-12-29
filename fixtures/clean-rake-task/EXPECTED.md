# clean-rake-task — expected result

The workflow runs both a direct Rake command (`rake lint`) and a
Bundler command (`bundle exec rake test`). The root `Rakefile`
defines both tasks.

**Expected with a Rake resolver: 0 findings, exit 0.**
Both segments should be checked and resolve to the `lint` and
`test` tasks respectively.

**Verified today (no Rake resolver):** 0 findings, exit 0,
`checked` = 0. Both segments are skipped as
`bare-command-no-local-target`. Registration in `run_tests.py`
waits for the resolver because the clean corpus requires `checked > 0`.
