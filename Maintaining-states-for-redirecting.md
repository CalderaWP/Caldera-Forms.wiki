When redirecting away from a form mid-process, it's important to maintain the `process_id`. This is the submissions `temporary storage` so it can remember where it was.

If you need to redirect away from the form to do another task, like payment gateway or an oAuth request, you can continue on the process by adding the `process_id` to the return form url which looks like `?cf_pt=_cf_process_53cfb8a38fb1d`. The `cf_pt` indicates a `Transient Process` meaning reprocess the stored form state.

Using the `cf_er=` will return the form pre_populated with the stored state values and any notes and errors that may be set.

States are saved on a pre_process return or a process transdata error. All processors will be processed again on a `cf_pt` so saving your own values in the `$transdata` value is important to retain states.