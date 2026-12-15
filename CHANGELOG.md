# Changelog

All notable changes to this project will be documented in this file.
Each new release typically also includes the latest modulesync defaults.
These should not affect the functionality of the module.

## [v4.0.0](https://github.com/saz/puppet-vim/tree/v4.0.0) (2026-12-15)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v3.1.0...v4.0.0)

**Breaking changes:**

- drop EOL Debian and Ubuntu OS [\#40](https://github.com/saz/puppet-vim/pull/40) ([saz](https://github.com/saz))
- replace puppet requirement by openvox [\#39](https://github.com/saz/puppet-vim/pull/39) ([saz](https://github.com/saz))

**Implemented enhancements:**

- add Debian 13, Ubuntu 26.04, CentOS 10, RedHat 10 support [\#43](https://github.com/saz/puppet-vim/pull/43) ([saz](https://github.com/saz))
- add support for openvox 9 [\#42](https://github.com/saz/puppet-vim/pull/42) ([saz](https://github.com/saz))
- allow stdlib \< 11 [\#41](https://github.com/saz/puppet-vim/pull/41) ([saz](https://github.com/saz))

**Merged pull requests:**

- Update to module template files [\#36](https://github.com/saz/puppet-vim/pull/36) ([saz](https://github.com/saz))

## [v3.1.0](https://github.com/saz/puppet-vim/tree/v3.1.0) (2024-10-14)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v3.0.0...v3.1.0)

**Closed issues:**

- remove legacy fact and make puppet 8 happy [\#30](https://github.com/saz/puppet-vim/issues/30)

**Merged pull requests:**

- prepare release: v3.1.0 [\#35](https://github.com/saz/puppet-vim/pull/35) ([saz](https://github.com/saz))
- Replace legacy facts by structured facts [\#34](https://github.com/saz/puppet-vim/pull/34) ([saz](https://github.com/saz))
- Update to module template files [\#33](https://github.com/saz/puppet-vim/pull/33) ([saz](https://github.com/saz))

## [v3.0.0](https://github.com/saz/puppet-vim/tree/v3.0.0) (2024-05-23)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.8.0...v3.0.0)

**Merged pull requests:**

- release: v3.0.0 [\#29](https://github.com/saz/puppet-vim/pull/29) ([saz](https://github.com/saz))
- update supported Debian/Ubuntu OS [\#28](https://github.com/saz/puppet-vim/pull/28) ([saz](https://github.com/saz))
- allow stdlib \< 10 [\#27](https://github.com/saz/puppet-vim/pull/27) ([saz](https://github.com/saz))
- drop Puppet 6 support [\#26](https://github.com/saz/puppet-vim/pull/26) ([saz](https://github.com/saz))
- Update to module template files [\#25](https://github.com/saz/puppet-vim/pull/25) ([saz](https://github.com/saz))

## [v2.8.0](https://github.com/saz/puppet-vim/tree/v2.8.0) (2022-07-15)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.7.1...v2.8.0)

**Closed issues:**

- Supported for Puppet 6? [\#19](https://github.com/saz/puppet-vim/issues/19)

**Merged pull requests:**

- Update from modulesync\_config [\#24](https://github.com/saz/puppet-vim/pull/24) ([saz](https://github.com/saz))
- Format params list [\#23](https://github.com/saz/puppet-vim/pull/23) ([deric](https://github.com/deric))
- Use Puppet Types [\#22](https://github.com/saz/puppet-vim/pull/22) ([deric](https://github.com/deric))
- Add dependency of the conf file to the package [\#20](https://github.com/saz/puppet-vim/pull/20) ([jonhattan](https://github.com/jonhattan))
- Add Archlinux support [\#18](https://github.com/saz/puppet-vim/pull/18) ([Arakmar](https://github.com/Arakmar))
- freebsd renamed vim-lite to vim-console [\#17](https://github.com/saz/puppet-vim/pull/17) ([ghost](https://github.com/ghost))

## [v2.7.1](https://github.com/saz/puppet-vim/tree/v2.7.1) (2018-07-17)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.7.0...v2.7.1)

## [v2.7.0](https://github.com/saz/puppet-vim/tree/v2.7.0) (2018-01-12)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.6.0...v2.7.0)

**Closed issues:**

- Please consider skip\_defaults\_vim  [\#16](https://github.com/saz/puppet-vim/issues/16)

**Merged pull requests:**

- add missing conf variable for FreeBSD [\#15](https://github.com/saz/puppet-vim/pull/15) ([Wayneoween](https://github.com/Wayneoween))

## [v2.6.0](https://github.com/saz/puppet-vim/tree/v2.6.0) (2017-06-24)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.5.0...v2.6.0)

**Closed issues:**

- missing variable causes error on centos [\#13](https://github.com/saz/puppet-vim/issues/13)

**Merged pull requests:**

- add missing test\_editor\_set variable on several platforms [\#14](https://github.com/saz/puppet-vim/pull/14) ([GeoffWilliams](https://github.com/GeoffWilliams))

## [v2.5.0](https://github.com/saz/puppet-vim/tree/v2.5.0) (2017-01-06)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.4.0...v2.5.0)

**Closed issues:**

- set\_as\_default override may cause error [\#12](https://github.com/saz/puppet-vim/issues/12)

**Merged pull requests:**

- added ability to add custom lines to vimrc [\#11](https://github.com/saz/puppet-vim/pull/11) ([sabufe](https://github.com/sabufe))
- Added Solaris support [\#10](https://github.com/saz/puppet-vim/pull/10) ([sabufe](https://github.com/sabufe))

## [v2.4.0](https://github.com/saz/puppet-vim/tree/v2.4.0) (2015-06-06)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.3.2...v2.4.0)

**Merged pull requests:**

- Add ruler, backspace, nocompatible, matchparen options [\#9](https://github.com/saz/puppet-vim/pull/9) ([somegithubuser](https://github.com/somegithubuser))

## [v2.3.2](https://github.com/saz/puppet-vim/tree/v2.3.2) (2014-11-14)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.3.1...v2.3.2)

## [v2.3.1](https://github.com/saz/puppet-vim/tree/v2.3.1) (2014-11-14)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.3.0...v2.3.1)

## [v2.3.0](https://github.com/saz/puppet-vim/tree/v2.3.0) (2014-11-14)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.2.0...v2.3.0)

## [v2.2.0](https://github.com/saz/puppet-vim/tree/v2.2.0) (2014-09-14)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.1.0...v2.2.0)

**Merged pull requests:**

- added ability to add key mapping to vimrc [\#8](https://github.com/saz/puppet-vim/pull/8) ([zanloy](https://github.com/zanloy))
- Add support for Suse [\#7](https://github.com/saz/puppet-vim/pull/7) ([t-8ch](https://github.com/t-8ch))
- Add opt\_indent and opt\_lastposition to README.md [\#6](https://github.com/saz/puppet-vim/pull/6) ([bstoutenburgh](https://github.com/bstoutenburgh))

## [v2.1.0](https://github.com/saz/puppet-vim/tree/v2.1.0) (2014-02-22)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.0.3...v2.1.0)

**Closed issues:**

- 'ensure' attribute of conf file is not valid when autoupgrade is enabled [\#3](https://github.com/saz/puppet-vim/issues/3)
- Add RedHat support [\#1](https://github.com/saz/puppet-vim/issues/1)

**Merged pull requests:**

- Add parameters on autocmd section [\#5](https://github.com/saz/puppet-vim/pull/5) ([FlorentPoinsaut](https://github.com/FlorentPoinsaut))

## [v2.0.3](https://github.com/saz/puppet-vim/tree/v2.0.3) (2014-02-01)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.0.2...v2.0.3)

## [v2.0.2](https://github.com/saz/puppet-vim/tree/v2.0.2) (2014-02-01)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.0.1...v2.0.2)

**Merged pull requests:**

- Fix mistake in 'ensure' attribute of conf file when autoupgrade is enabled [\#4](https://github.com/saz/puppet-vim/pull/4) ([FlorentPoinsaut](https://github.com/FlorentPoinsaut))
- New functionalities [\#2](https://github.com/saz/puppet-vim/pull/2) ([diegolima](https://github.com/diegolima))

## [v2.0.1](https://github.com/saz/puppet-vim/tree/v2.0.1) (2012-09-25)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v2.0.0...v2.0.1)

## [v2.0.0](https://github.com/saz/puppet-vim/tree/v2.0.0) (2012-01-19)

[Full Changelog](https://github.com/saz/puppet-vim/compare/v1.0.2...v2.0.0)

## [v1.0.2](https://github.com/saz/puppet-vim/tree/v1.0.2) (2011-12-21)

[Full Changelog](https://github.com/saz/puppet-vim/compare/f94cdae75b79c4a49e558eb244198ab40848c02d...v1.0.2)



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
