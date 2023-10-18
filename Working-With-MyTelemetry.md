MyTelemetry can be enabled with feature "my-telemetry".

# How to use it in Subscriber case

Every time new message is arriving, there is an option to track event in telemetry server.

```rust
#[async_trait::async_trait]
impl SubscriberCallback<MySbModel> for DepositConfirmationSubscriber {
    async fn handle_messages(
        &self,
        messages_reader: &mut MessagesReader<MySbModel>,
    ) -> Result<(), MySbSubscriberHandleError> {


        while let Some(msg) = messages_reader.get_next_message() {
            //We decided to start tracking event with telemetry (we can cancel our decision to track our event in the future)
            let my_telemetry = msg.my_telemetry.engage_telemetry();

            let message = msg.take_message();

            /// now we are handing our message. If fn returns true - we would like to write telemetry event to server
            let write_telemetry = handle_my_message(&message);

            if write_telemetry{
               // If we decide to add additional tags to our telemetry event we can do that
               message.my_telemetry.add_tag("bidask", format!("{operation:?}"));
            }
            else{
              //We desided not to write telemetry at the end of the day - we can mark it to ignore to write
              message.my_telemetry.ignore_this_event();
            }
        }

        Ok(())
    }
}


async fn handle_my_message(msg: &MySbModel)->bool{
  // Returns true if we want event to be writtent to server
}

```