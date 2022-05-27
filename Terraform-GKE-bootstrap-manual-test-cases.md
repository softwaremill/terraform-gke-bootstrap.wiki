Manual test cases for GKE terraform module!

| Test ID | Technique | Test Description                                            | Expected results     | 27.05.2022 Status |
| ------- | --------- | :---------------------------------------------------------: | -------------------- | ----------------- |
| #1      | Manual    | Run module without passing `project_id`, `create_project` flag enable. Let module create the project and enable proper apis  | Module should create project and enable all apis   |   |
| #2      | Manual    |  Run module with passing `project_id`, `create_project` flag disable. Project should be created in advance  |   |   |
| #3      | Manual    |   |   |   |
