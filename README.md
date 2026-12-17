
# Jenkins QA Automation Demo

I used the Jenkins API to set up a multi-configuration project, then used Selenium to verify how Jenkins displayed that configuration. This case study follows my contribution to a shared QA automation framework from acceptance criteria through a passing CI run and a request for peer review.

[Watch the demo on YouTube](https://www.youtube.com/watch?v=LCbZNG4T5P0)

## What I tested

**US_04.007 · TC_04.007.06** — When a Jenkins multi-configuration project has a build timeout configured, **Configure → Environment** should display **“Terminate a build if it’s stuck”** as selected.

## API setup and UI verification

I used a Pytest fixture to create the project through the team's Jenkins API helper. The XML supplied the timeout configuration before the browser opened the page, so the UI test could focus on one assertion.

```python
@pytest.fixture
def create_multiconfig_project_with_env_options_terminate_build_api(jenkins_steps):
    jenkins_steps.post_create_item(
        project_name,
        Config.config_terminate_build_xml,
    )
```

I reused the framework’s Page Objects to navigate to Configure and check the actual checkbox state. Allure recorded the assertion as a named step and linked the test to its GitHub issue.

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

The excerpts are lightly edited for readability and use the original team framework’s helpers.

## CI and code review

I ran the test locally, opened **PR #916**, and requested peer review. Both GitHub Actions checks passed. The required review approvals were pending when the demo was recorded.

**Tools** — Jenkins, Python, Pytest, Selenium WebDriver, Page Object Model, Allure, and GitHub Actions

## Demo screenshots 

Local Pytest run in PyCharm — 1 test passed (test_terminate_build_selected)

<img width="818" height="489" alt="Screenshot 2026-12-17 at 9 44 41 AM" src="https://github.com/user-attachments/assets/c71d2975-b040-457d-8e6b-b96706d5b09e" />


Allure report — TC_04.007.06 passed

<img width="820" height="488" alt="Screenshot 2026-12-17 at 9 47 30 AM" src="https://github.com/user-attachments/assets/1fd09691-16de-4244-8d3a-d68e503889ac" />


PR #916 — both GitHub Actions checks passed

<img width="667" height="444" alt="Screenshot 2026-12-17 at 1 50 57 PM" src="https://github.com/user-attachments/assets/30e2a44d-081c-4ac5-a202-a8609e85d9dc" />



