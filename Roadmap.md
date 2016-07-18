## Allure 2 roadmap

The second version is all about plugins and extendability. 

### Test Results

Allure 2 supports multiply formats for test results. Also it's possible to create a plugin
to support new formats.

- [x] Make it able to use generate a report from other test result formats.
- [ ] Create a separate type for such plugins.

#### Backward compatibility

- [x] Ability to generate report from from `Allure 1` Model.

#### Build-in support for *surefire.xml*

- [x] Basic support for surefire format. 
- [ ] Support for retry feature.

#### Allure 2 Model

- [x] Make a first draft for new model.
- [ ] Basic support for new format.
- [ ] Support all the features (test fixtures, test case multi failure, step parameters etc).
