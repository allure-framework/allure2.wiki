# Allure 2 roadmap

The second version is all about plugins and extendability. 

## Test Results

Allure 2 supports multiply formats for test results. Also it's possible to create a plugin
to support new formats.

- [x] Make it able to use generate a report from other test result formats.
- [ ] Create a separate type for such plugins.

### Backward compatibility

- [x] Ability to generate report from from `Allure 1` Model.

### Build-in support for *surefire.xml*

- [x] Basic support for surefire format. 
- [ ] Support for retry feature.

### Allure 2 Model

- [x] Make a first draft for new model.
- [ ] Basic support for new format.
- [ ] Support all the features (test fixtures, test case multi failure, step parameters etc).

## Plugins

Allure 2 have a lot of extensions point for now. In general you can create a widget, add a new grouping 
or some kind of view (basically it is able to add a custom script to report index.html). Also it is possible to support other types of test results. 

- [x] Java plugins API.
- [x] JS plugins API.
- [x] Plugins packaging.
- [x] Plugins loading.
- [ ] General plugins configuration (such as is the plugin enabled or plugin priority).
- [ ] Extended plugins configuration (plugin-specific configuration).
- [ ] List all the extension points. 
- [ ] 

### Widgets

- [ ] Default widget ordering.
- [ ] Ability to hide some widgets.

### Tabs 

- [ ] Ability to disable tabs.
- [ ] Links between tabs.
- [ ] Add a settings tab [#381](https://github.com/allure-framework/allure-core/issues/381).
- [ ] Add a system info tab [#587](https://github.com/allure-framework/allure-core/issues/587).

## Core Features

- [x] New face.
- [x] Tree view for default tabs.
- [ ] Test Retries.
- [ ] Support for test fixtures.
- [ ] Multifailure.
- [ ] Parameterized tests.
- [ ] Parameterized steps.
- [ ] Test Environment.

## Plugins Example
- [ ] Theme plugin
- [ ] Custom categories plugin 
- [ ] Custom test case view plugin
