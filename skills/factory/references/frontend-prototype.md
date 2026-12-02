# Frontend prototypes in Plan

Produce images of the planned after-state before implementing a feature that changes what users see or how they interact. For an extension to a mature product, the input is the existing rendered surface.

## Capture the current product

1. Finish enough of the plan to identify the behavior, entry points, affected screens, and acceptance criteria. Use the project's design system and a relevant design skill to work out hierarchy, placement, and interaction states.
2. Start the repository's normal development or preview entry point with the backend or other services needed for the affected experience. Use authorized test data or fixtures. Capture real screenshots of the relevant route, viewport, and state. Include surrounding UI that should be preserved. Record the baseline revision or build and label each capture by screen and state.
3. If local startup fails, diagnose it and try an authorized preview of the matching UI or an owner-provided screenshot showing the actual current product. Record which build or source the screenshot came from. If the required baseline or an image tool that accepts it is unavailable, report the specific blocker and keep the affected feature in Plan.

For a greenfield screen, start from the nearest relevant surface in the same application or an owner-provided design reference when available. Where the product has no current UI, ground the initial image in the accepted plan and the project's visual direction and label it as a new surface.

## Generate the after-state

Pass the captured screenshot as an actual image input to ImageGen in edit or reference mode. Use another authorized image editor with equivalent reference-image support if the runner provides it. Identify each input by screen and state. Derive the changes in the prompt from the planned implementation, including the controls, content, and state the product will be able to show. Specify which surrounding layout, spacing, typography, color, and components to preserve. Use representative test content and omit sensitive data.

Use this structure for the image prompt.

> Edit the attached screenshot of the existing chat thread at desktop width. Preserve the navigation, message layout, colors, type, spacing, and existing controls. Add the planned retry panel directly beneath the selected failed response, using the app's existing secondary button treatment. Show the failure explanation, the Retry button, and the rest of the thread in its current layout. Generate the failed-response state as a plausible screenshot of the feature after implementation.

Create the minimum set that supports a design decision. Generate separate before-to-after edits for distinct routes, states, and viewport layouts when their differences matter. For a multi-step interaction, prototype meaningful moments such as the resting state, opened panel, retry progress, and failure state. Several new states can use the same real baseline capture. Describe transitions, keyboard behavior, responsiveness, and other behavior that static images cannot show in the written acceptance criteria.

Use the images as the Plan prototype format. Keep HTML, CSS, JSX, and other frontend code in Implement.

## Present, approve, and verify

1. Save baseline and prototype images as separate artifacts with stable filenames or IDs in the run's authorized artifact location. Inspect the generated images against the screenshot and plan, then regenerate the affected screen if it introduces unplanned changes or implausible controls.
2. Show the actual prototype images to the owner in Plan. Label the screen and state, explain the planned change in one sentence, and ask the owner to approve the set or identify the changes they want. Resume the affected feature only after explicit approval of the selected images. Attach the decision to the active spec or scoped brief and the exact image references. After a revision, carry forward approvals for still-applicable images and get new approval for the materially changed or added states.
3. Give Implement and Review the approved images, matching states and viewports, and written behavior criteria. Implement follows the approved design. Review captures the candidate at the corresponding states and checks layout, hierarchy, and important details against the references. Test interactions through the actual app. Send departures that materially change the approved design back through Plan.
