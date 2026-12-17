
# Jenkins QA Automation Demo

<img width="1280" height="640" alt="Jenkins-QA-1" src="https://github.com/user-attachments/assets/ae073324-ef32-40f8-b43d-10a04184c467" />


I turned a Jenkins configuration user story into automated checks for a shared QA framework. I used the Jenkins API to prepare the job configuration, Selenium to verify what users see, and Allure to connect the result back to the test case. This case study shows the test design, code, and pull request evidence.

[Watch the demo on YouTube](https://www.youtube.com/watch?v=LCbZNG4T5P0)

## From acceptance criteria to test coverage

**US_04.007** covers the Environment section of a Jenkins multi-configuration project. The work included checking that the section is visible, verifying configuration options, and checking what happens after Save.

| Coverage | What the test verifies |
| --- | --- |
| **TC_04.007.01 · Environment visibility** | The Configure page displays the Environment section. |
| **TC_04.007.06 · Build timeout** | After the project is created with a timeout configured, the UI shows **“Terminate a build if it’s stuck”** as selected. |
| **TC_04.007.07 · Save and navigation** | A selected option can be saved, and the flow returns from Configure to the project page. |

The timeout scenario is the focus of **PR #916**. The Save scenario and parameterized checks below show additional coverage from the local project.

**Jenkins Configure · Environment options for a multi-configuration project**

<!-- Insert the Jenkins Environment screenshot here. -->

## Framework structure

These are the relevant files in the original team repository.

```text
JenkinsQA_Python_2025_spring/
├── pages/
│   ├── main_page.py
│   ├── multi_config_project_page.py
│   └── multi_config_project_config_page.py
└── tests/
    └── api/
        ├── steps/
        └── tests_ui/
            └── multiconfig_config/
                ├── data.py
                ├── conftest.py
                └── test_environment_visible.py
```

`data.py` defines the XML job configuration. `conftest.py` passes it to the shared Jenkins API helper. The Page Objects handle navigation and expose the configuration controls. The test asserts the observable state and records the check in Allure.

## API setup and browser verification

I used a fixture to create a project with the timeout already configured. That kept the test focused on whether the Jenkins UI correctly reflected the stored configuration.

```python
@pytest.fixture
def create_multiconfig_project_with_env_options_terminate_build_api(jenkins_steps):
    jenkins_steps.post_create_item(
        project_name,
        Config.config_terminate_build_xml,
    )
```

The test follows the project's Page Objects from the Jenkins main page to Configure. The named Allure step makes the assertion easy to identify in the report.

```python
@allure.title("Verify the build timeout checkbox is selected")
def test_terminate_build_selected(
    create_multiconfig_project_with_env_options_terminate_build_api,
    main_page,
):
    project_page = main_page.go_to_multiconfig_project_page(project_name)
    config_page = project_page.go_to_configure_page()

    with allure.step("Verify 'Terminate a build if it's stuck' is selected"):
        assert config_page.is_elements_selected(
            config_page.Locators.TERMINATE_BUILD_CHECKBOX
        )
```

**Local Pytest run in PyCharm · `test_terminate_build_selected` passed**

<!-- Insert the PyCharm screenshot showing “Tests passed: 1 of 1 test”. -->

## Extending coverage with parametrization

The local suite also contains a parameterized Save flow for five Environment options: workspace cleanup, secret text or files, console timestamps, published build scans, and build timeout.

Each case supplies its own API fixture and checkbox locator. Pytest gives each case a readable ID, and the test sets an option-specific Allure title. The same test body checks the selected state, clicks Save, and verifies that Jenkins leaves the Configure URL.

```python
@pytest.mark.parametrize(
    "title, fixture_name, locator_name",
    CASES,
    ids=[case[0] for case in CASES],
)
```

```python
request.getfixturevalue(fixture_name)
allure.dynamic.title(f"UI: '{title}' checkbox is selected and config can be saved")
locator = getattr(config_page.Locators, locator_name)
```

The excerpts are lightly edited for readability and rely on helpers from the original team framework.

## Reporting, CI, and code review

**Allure · Passing result for TC_04.007.06**

The archived report shows a run of the timeout checkbox scenario with its test case ID, setup, assertion, and teardown. The setup shown in this report creates the project through the UI.

<!-- Paste your existing Allure image line here. -->

**GitHub Actions · PR #916**

I pushed the API-backed version, opened the pull request, and requested peer review. Both GitHub Actions checks passed, including the required Pytest check. Two approving reviews were still required at the time of the screenshot.

<!-- Paste your existing PR #916 image line here. -->

**Tools** — Jenkins, Python, Pytest, Selenium WebDriver, Page Object Model, Allure, PyCharm, Git, and GitHub Actions.
## Demo screenshots 

Local Pytest run in PyCharm — 1 test passed (test_terminate_build_selected)

<img width="818" height="489" alt="Screenshot 2026-12-17 at 9 44 41 AM" src="https://github.com/user-attachments/assets/c71d2975-b040-457d-8e6b-b96706d5b09e" />


Allure report — TC_04.007.06 passed

<img width="820" height="488" alt="Screenshot 2026-12-17 at 9 47 30 AM" src="https://github.com/user-attachments/assets/1fd09691-16de-4244-8d3a-d68e503889ac" />


PR #916 — both GitHub Actions checks passed

<img width="667" height="444" alt="Screenshot 2026-12-17 at 1 50 57 PM" src="https://github.com/user-attachments/assets/30e2a44d-081c-4ac5-a202-a8609e85d9dc" />



