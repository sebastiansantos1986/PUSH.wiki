# Jamf integration

Developer: Sebastian Santos · Client 1.16.7 / Admin 1.16.10

Use PUSH Admin → Publish to Jamf. Select the reviewed deployment type and approved pilot. Publishing creates or updates owned packages/scripts/policies, validates read-back and leaves policies disabled. Activate the pilot separately after inspecting names/IDs and scope.

Optional offers use an ongoing Self Service policy and a repeatable, event-only prerequisite repair policy. The existing project-owned event is reused across package updates. Working current clients skip repair; outdated/missing/damaged clients are repaired and rechecked before upgrade requests. Required campaigns remain separate, including when both modes are published together.

The bundled publisher requires Jamf Pro 11.5+ and a cloud distribution point. See [[Self Service]] for the exact role privileges. Updating group names requires Update Static Computer Groups or Update Smart Computer Groups, depending on group type.

## Interrupted publishing

Inspect the saved receipt and actual server state before Review / resume prepared kit. The publisher does not automatically replay uncertain writes. An HTTP 500 upload may leave a package record; avoid duplicate records. A 401 requires checking client enablement, role association/privileges and fresh authorization. A 409 needs review of the specific policy/server conflict.

Old downgrade policies can reinstall an obsolete client after a newer package succeeds. Review and retire those policies deliberately. An installer success message does not prove the intended payload version is installed.

[Detailed current guide](https://github.com/sebastiansantos1986/PUSH/blob/main/docs/SELF-SERVICE.md)
