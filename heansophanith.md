# DevOps Conception Class
- Student: Hean sophanith

## Lesson 2: My CI/CD pipeline
- Project: [Flutter app + nodejs API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design
Develop -> Test -> Prepare release -> Deploy -> Feedback
1. Develop: Code API /api/listing/search + Search screen | developer | committed code | [manual]
2. Test: Call API search + Check search screen | developer/tester | Test result | [auto + manual]
3. Prepare release: Tag app version v1.0.1 | developer | tagged version + APK | [auto]
4. Deploy: [action] | [person] | [outcome] | [auto]
5. Feedback: [action] | [person] | [outcome] | [manual]


### Controls
On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
