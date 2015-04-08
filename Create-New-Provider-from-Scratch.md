# Steps to Follow

* `bundle gem fog-provider`
* create `CONTRIBUTING.md`
* create `CONTRIBUTORS.md`
* create `LICENSE.md` linking to `CONTRIBUTORS.md`
* remove `LICENSE.txt`
* create `.ruby-version`
* create `.ruby-gemset`
* create `.travis.yml` with support for `1.8.7`, `1.9.2`, `1.9.3`, `2.0.0`, `2.1.5`, `ree` and `jruby`
* create folder `gemfiles` with different dependencies to acomodate `1.8.7` and `1.9.2`
* create `Rakefile` with `minitest` as the default task
* update `fog-provider.gemspec`
* update `README.md`
* create `spec/minitest_helper.rb`

* In case of extraction:
	* `CONTRIBUTORS.md` 
		* `git shortlog -sne lib/fog/provider`
		* `git shortlog -sne lib/fog/provider.rb`
		* `git shortlog -sne tests/provider`
		* `git shortlog -sne lib/fog/bin/provider.rb`
	* `Rakefile`
		* Add support for `shindo` and run both `shindo` and `minitest` on the default task
	* Move the files from `fog`
	* Fix orphan `require`'s
	* Move `provider/core.rb` content to the file `fog/provider.rb` and remove the references to it
* When coding:
	* Use `autoload` as much as possible to avoid loading time issues ([#3430](https://github.com/fog/fog/issues/3430))
* For examples take a look at one of:
	* [`fog-xenserver`](https://github.com/fog/fog-xenserver)
	* [`fog-google`](https://github.com/fog/fog-google)
	* [`fog-aws`](https://github.com/fog/fog-aws)