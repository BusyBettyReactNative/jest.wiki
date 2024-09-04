"I am providing you with the following feedback data for an employee, which includes leadership acumen criteria, manager feedback, peer feedback, and self-feedback. Your task is to analyze this data and determine if the employee meets the leadership acumen expectations.

Review the leadership acumen criteria and evaluate the feedback against it.
Give higher priority to the manager's feedback when assessing the employee's leadership acumen, considering it more heavily than peer or self-feedback.
Identify any specific examples within the feedback that demonstrate the employee's leadership skills. If examples are found, cite them explicitly, noting the source (e.g., manager, peer, or self-feedback), with emphasis on manager-provided examples.
If no examples of leadership are found in the feedback, clearly state that there are no supported instances of leadership.
Data:

Leadership Acumen Criteria: [Insert criteria here]
Manager Feedback (Weighted Heavily): [Insert manager feedback here]
Peer Feedback: [Insert peer feedback here]
Self Feedback: [Insert self-feedback here]

<feedbackAnalysis>
    <criteria>
        <leadershipAcumen>
            <!-- Insert leadership acumen criteria here -->
        </leadershipAcumen>
    </criteria>
    <feedback>
        <managerFeedback weight="high">
            <!-- Insert manager feedback here -->
        </managerFeedback>
        <peerFeedback weight="medium">
            <!-- Insert peer feedback here -->
        </peerFeedback>
        <selfFeedback weight="low">
            <!-- Insert self-feedback here -->
        </selfFeedback>
    </feedback>
</feedbackAnalysis>




Refining Leadership Acumen Evaluation Prompt for Gemini 1.5
Title:
As a prompt engineer, I want to refine the leadership acumen evaluation prompt in Gemini 1.5 so that it delivers clear, professional, and weighted feedback analysis to assess employee leadership skills.

Description:
In order to effectively assess employee leadership acumen based on feedback from managers, peers, and self-reports, I need to refine the existing Gemini 1.5 prompt. The refined prompt must prioritize manager feedback (with higher weighting), incorporate peer and self-feedback as supporting sources, and return a professional, well-structured report that HR and leadership teams can use to make decisions.

Acceptance Criteria:

Feedback Weighting:

Manager feedback is weighted more heavily than peer and self-feedback in the leadership assessment.
Professional Tone and Format:

The output includes a well-defined header: "Leadership Acumen Evaluation."
The report is written in a formal, professional tone, suitable for HR and leadership use.
Citing Feedback Examples:

The evaluation includes specific examples of leadership drawn from the feedback, clearly citing their sources (manager, peer, or self).
If no examples of leadership are present, the output must state: "There are no supported instances of leadership in the provided feedback."
XML Tagging for Feedback Structure:

The feedback data is structured using XML tags with weight attributes (e.g., <managerFeedback weight="high">) to ensure the prioritization of manager feedback in the analysis.
Tasks:

Implement the XML structure for manager, peer, and self-feedback within the prompt.
Instruct Gemini 1.5 to prioritize manager feedback in its evaluation and example selection.
Ensure that the output has a professional tone, formatted with a clear header.
Add conditions for Gemini to indicate if no leadership examples are present.
Example Scenario:

Given that an employee has received feedback from their manager, peers, and themselves,
When the prompt is fed into Gemini 1.5,
Then Gemini should return a professional report, prioritizing manager feedback, and providing clear examples of leadership (if present) or stating there are no supported leadership instances (if none are found).