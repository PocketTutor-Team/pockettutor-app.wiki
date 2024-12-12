## Commented during sprint 8

### app/src/androidTest/java/com/github/se/project/ui/certification/EpflVerificationCardTest.kt
```
  @Test
  fun sciperInputValidation() {
    var capturedSciper = ""

    composeTestRule.setContent {
      EpflVerificationCard(
          sciper = "",
          onSciperChange = { capturedSciper = it },
          verificationState = CertificationViewModel.VerificationState.Idle,
          onVerifyClick = {},
          onResetVerification = {})
    }

    composeTestRule.waitForIdle()

    composeTestRule.onNode(hasSetTextAction()).performTextInput("1234567")
    assert(capturedSciper.length <= 6) { "SCIPER input should not exceed 6 digits" }
  }
```

## Commented during sprint 9

### app/src/androidTest/java/com/github/se/project/ui/certification/EpflVerificationCardTest.kt
```
@Test
  fun cardShowsSuccessState() {
    val successResult =
        VerificationResult.Success(
            firstName = "John",
            lastName = "Doe",
            academicLevel = AcademicLevel.BA1,
            section = Section.IN)

    composeTestRule.setContent {
      EpflVerificationCard(
          sciper = "123456",
          onSciperChange = {},
          verificationState = CertificationViewModel.VerificationState.Success(successResult),
          onVerifyClick = {},
          onResetVerification = {})
    }

    composeTestRule.waitForIdle()

    composeTestRule.onNodeWithText("Verified as John Doe").assertExists()
    composeTestRule.onNodeWithText("IN - BA1").assertExists()
  }
```
```
@Test
  fun cardShowsInitialState() {
    composeTestRule.setContent {
      EpflVerificationCard(
          sciper = "",
          onSciperChange = {},
          verificationState = CertificationViewModel.VerificationState.Idle,
          onVerifyClick = {},
          onResetVerification = {})
    }

    composeTestRule.waitForIdle()

    composeTestRule.onNodeWithText("EPFL Verification").assertExists()
    composeTestRule
        .onNodeWithText(
            "Verify your EPFL status by scanning your Camipro card or entering your SCIPER number.")
        .assertExists()
    composeTestRule.onNode(hasSetTextAction()).assertExists()
  }
```