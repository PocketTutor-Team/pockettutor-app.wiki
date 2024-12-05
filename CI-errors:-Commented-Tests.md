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