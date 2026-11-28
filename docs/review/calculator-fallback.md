# Keep the IAS calculator fallback consistent with the model

Tracks #10.

The [published default calculator input](https://github.com/TheIlluminate92/ogame-project-orion/blob/c74ecf5f20327dd44bd8fccb562c566088e85198/calculators.html#L83-L102) is IAS 15. The initial HTML says 12,531 Lithium per hour. The shipped historical model gives 9,624 under its documented assumptions and overwrites the static value during initialization. A disabled, failed or delayed script leaves the static number visible.

Use a neutral placeholder until a result is calculated, or derive the fallback from the same model. Verify the default loaded result and the no-script display with an approved offline fixture. Reuse the owner-prepared fallback correction if it is included in the next approved release. No application behavior changed in this draft.
