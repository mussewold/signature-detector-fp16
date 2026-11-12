
# --------------------------------------------------------------------------
# Final decision
# --------------------------------------------------------------------------
 
MIN_DIFFERENCES_FOR_INCONSISTENT = 3     # Comparer "significant_difference" verdicts
MIN_ATTRIBUTE_DIFFS_FOR_INCONSISTENT = 2  # Describer attributes that differ
MAX_ATTRIBUTE_DIFFS_FOR_CONSISTENT = 1
 
 
def decide(description: dict, comparison: dict) -> dict:
    """Make the final decision from the two validated outputs.
 
    Returns {"decision": "consistent" | "inconsistent" | "refer", "reasons": [...]}.
    The security review runs first and wins: any reason there means "refer".
    "consistent" and "inconsistent" each need both calls to point the same
    way; everything in between goes to a human.
    """
    reasons = security_review(description, comparison)
    if reasons:
        return {"decision": "refer", "reasons": reasons}
 
    one, two = description["image_1"]["attributes"], description["image_2"]["attributes"]
    attribute_diffs = [
        name for name in ATTRIBUTES
        if "cannot_determine" not in (one[name], two[name]) and one[name] != two[name]
    ]
    differences = [
        f["feature"] for f in comparison["findings"] if f["verdict"] == "significant_difference"
    ]
 
    if (
        len(differences) >= MIN_DIFFERENCES_FOR_INCONSISTENT
        and len(attribute_diffs) >= MIN_ATTRIBUTE_DIFFS_FOR_INCONSISTENT
    ):
        return {
            "decision": "inconsistent",
            "reasons": [
                f"significant differences in: {', '.join(differences)}",
                f"descriptions differ on: {', '.join(attribute_diffs)}",
            ],
        }
    if not differences and len(attribute_diffs) <= MAX_ATTRIBUTE_DIFFS_FOR_CONSISTENT:
        return {
            "decision": "consistent",
            "reasons": ["no significant differences, and the two descriptions agree"],
        }
    return {
        "decision": "refer",
        "reasons": [
            f"evidence is mixed: {len(differences)} significant differences, "
            f"{len(attribute_diffs)} differing attributes"
        ],
    }
