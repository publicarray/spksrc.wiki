[Differences between SynoCommunity/spksrc and publicarray/spksrc](https://github.com/SynoCommunity/spksrc/compare/master...publicarray:master)

* DNSCrypt-Proxy

  * Helpfile content
    * specifically publicarray/spksrc includes an Installation section while SynoCommunity/spksrc links to the online wiki
* INFO file
  * on publicarray/spksrc only one of `firmware` (deprecated) or `os_min_ver` keys are present. (this is so the package is compliant with synology's review process)
  * on SynoCommunity/spksrc both keys are used for backwards compatibility and for correct listing on SynoCommunity/spkrepo
* Continues Integration
  * publicarray/spksrc uses CircleCI for Continues integration, building and publishing the package onto github.