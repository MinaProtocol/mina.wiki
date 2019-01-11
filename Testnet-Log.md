This page is meant to be a living log of coda testnet deployments, tests and results.

Current Know Issues:
 - rocksdb lib external (not static, using symlink hack against 5.8 libs)

Upcoming Work:
 - presentation of work tree to track transactions and snarks as they happen [Viva](https://github.com/anvaka/VivaGraphJS)
 - Migrate to postake testing and deprecate posig
 - testsuite driven tests
 - weekly/nightly results report

Newest First (changelog style)

***
Date: 2019-01-10 Thursday
* Code: 0.1.27058-CI
* CI: https://circleci.com/gh/CodaProtocol/coda/27058
* PR: https://github.com/CodaProtocol/coda/pull/1391
* Settings: CODA_PROPOSAL_INTERVAL=60000 OMP_NUM_THREADS=16
* Hardware: closet

Ran for over an hour. Added ~20 accounts, no lost transactions.

Observation:
* ordering in get-public-keys changes when new accounts added. (newest on top) [1429](https://github.com/CodaProtocol/coda/issues/1429)

Fixed:
* ~~excess uuid ledgerdbs~~

Remaining:
* rocksdb dynamic
