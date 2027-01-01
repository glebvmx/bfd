# First BFD task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

Use an unauthenticated 24-byte Control packet. Vary Detect Mult between 0 and 1 and the incoming Hop Limit between 254 and 255. Replay one late event from the previous generation. It must not refresh the deadline.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
