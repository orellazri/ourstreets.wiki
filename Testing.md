### Testing Strategy
TBA

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```

### Test Cases

|Test ID|Test Description|Pre Condition|Test Steps|Test Data (inputs)|Expected Results|Actual Results|Pass/Fail|Severity|
|:-:|---|---|---|---|---|---|---|---|
|01|App's home page screen|||
|02|Reporting a hazard using the camera|
|03|Reporting a hazard using the gallery|
|04|Reporting a hazard of different types|
|05|Sign-in via Facebook|
|06|Sign-in via Google|
|07|Reporting without signing-in|
|08|Report summary & edit option|
|09|Report-sent screen|
|10|Reports history screen|
|11|Sign-up process|
|12|Options header for members/guests|
|13|Who we are screen|
|14|Media screen|
|15|Reports map screen|

### Notes

1. Severity - optional
2. Tests currently divided mostly by screens, then by actions within them.
3. Possible to reduce test cases by combinations (camera + type_1, gallery+type_2, etc.)
4. Test DB and mail system?
5. Iterations - a test case might fail the first time like Noa wanted but pass after a fix
6. Update risks, make sure tests relate to requirements
7. unit tests? automatic scripts?