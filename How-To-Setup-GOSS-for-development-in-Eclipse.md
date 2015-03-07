1. Install java 8 sdk
1. Install new version of eclipse ee (luna currently)
1. Install from eclipse marketplace bndtools and amdatu
1. Fork GOSS into your own github repository
1. Checkout your GOSS repository
1. Setup GOSS checked out location as the workspace in eclipse
1. Import checked out project as Existing Project into Workspace
1. Open bndtool perspective

Now you can make changes to the development code.

To test run the server:

1. Open tester-runner.bndrun under pnnl.goss.core.tester
1. On top right corner click Run OSGi

To change run arguments, open tester-runner.bndrun source and change properties under '-runproperties'.

You will see the server starting log on console.

To test server type gt:help. For more information look at How to test GOSS server.

To commit back to GOSS please create a pull request.