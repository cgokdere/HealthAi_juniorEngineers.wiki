<h1>🛡️ Definition of Done (DoD)</h1>
<p><strong>ML Visualization Tool Project</strong></p>

<p>The Definition of Done (DoD) establishes a shared understanding within the team of when a user story, feature, or increment is considered complete. It ensures that all delivered functionality meets the required quality standards, aligns with the ML Visualization Tool User Guide, and is suitable for demonstration in the Final Submission and Jury Showcase.</p>

<div style="background-color: #f8f9fa; padding: 15px; border-left: 5px solid #28a745; margin-bottom: 20px;">
  <strong>Scope:</strong> This DoD applies to all backlog items across the seven steps of the ML Visualization Tool pipeline.
</div>

<hr>

<h3>✅ General Completion Criteria</h3>
<p>A user story is considered Done only when all of the following conditions are met:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 20px;">
  <thead>
    <tr style="background-color: #e9ecef;">
      <th style="padding: 10px; text-align: left; border: 1px solid #dee2e6;" width="25%">Category</th>
      <th style="padding: 10px; text-align: left; border: 1px solid #dee2e6;">Requirements for Completion</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>⚙️ Functional</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">
        <ul style="margin: 0; padding-left: 20px;">
          <li>All acceptance criteria defined in the user story are fully satisfied.</li>
          <li>The implemented feature behaves exactly as described in the User Manual.</li>
          <li>The feature functions correctly within the appropriate step of the pipeline.</li>
          <li>No critical functionality is missing.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>🔄 Integration</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">
        <ul style="margin: 0; padding-left: 20px;">
          <li>The feature integrates seamlessly with the existing workflow.</li>
          <li>Step gating rules function correctly (locked/unlocked steps behave as intended).</li>
          <li>Data flows correctly between steps without loss or corruption.</li>
          <li>No regressions occur in previously completed steps.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>🧪 Testing</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">
        <ul style="margin: 0; padding-left: 20px;">
          <li>The feature has been manually tested by the development team.</li>
          <li>Testing has been performed in at least one target browser (Google Chrome or Microsoft Edge).</li>
          <li>Acceptance criteria scenarios (Given/When/Then) have been verified.</li>
          <li>Edge cases relevant to the feature have been tested.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>🔒 Data & Privacy</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">
        <ul style="margin: 0; padding-left: 20px;">
          <li>Uploaded datasets are processed according to validation requirements.</li>
          <li>Privacy constraints are respected (data remains within the browser session).</li>
          <li>No unintended storage or exposure of user data occurs.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>🎨 UI & Usability</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">
        <ul style="margin: 0; padding-left: 20px;">
          <li>The interface is consistent with the design described in the User Guide.</li>
          <li>Labels, controls, and messages use clear clinical language suitable for healthcare professionals.</li>
          <li>Visualizations render correctly and are readable.</li>
          <li>Navigation between steps is intuitive and functional.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>💻 Code Quality</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">
        <ul style="margin: 0; padding-left: 20px;">
          <li>Code implementing the feature has been reviewed by at least one other team member before merging.</li>
          <li>No unresolved review comments remain at the time of merge.</li>
          <li>Code is committed to the Git repository under the appropriate branch.</li>
          <li>The code is clean, readable, and appropriately commented.</li>
          <li>The build runs successfully without errors after the merge.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style="padding: 10px; border: 1px solid #dee2e6;"><b>📚 Documentation</b></td>
      <td style="padding: 10px; border: 1px solid #dee2e6;">
        <ul style="margin: 0; padding-left: 20px;">
          <li>Relevant documentation has been updated if the feature introduces changes to behavior.</li>
          <li>User-facing text matches the terminology used in the User Guide.</li>
          <li>Any new configuration steps are documented in SETUP.md if applicable.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<hr>

<h3>🚀 MVP Release Readiness (Steps 1–5)</h3>
<p>For features included in the MVP (Steps 1-5 pipeline), the following additional criteria must be met:</p>
<ul>
  <li>The feature contributes to a complete end-to-end workflow.</li>
  <li>It does not introduce inconsistencies that block model training or evaluation.</li>
  <li>It supports safe interpretation of machine learning outputs by healthcare professionals.</li>
  <li>The feature has been demonstrated successfully in at least one full pipeline run covering Steps 1 through 5.</li>
</ul>

<hr>

<h3>🏁 Final Approval</h3>
<div style="padding: 15px; border: 1px dashed #6c757d; background-color: #fdfdfe;">
  <p style="margin-top: 0;"><strong>Product Owner Validation:</strong></p>
  <ul style="margin-bottom: 10px;">
    <li>The Product Owner has reviewed the feature against the acceptance criteria.</li>
    <li>The feature delivers clinical value and educational impact consistent with project goals.</li>
  </ul>
  <p style="margin-bottom: 0; color: #dc3545; font-weight: bold;">Only after Product Owner approval may the story be moved to the "Done" column in Jira.</p>
</div>