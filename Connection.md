`Leapp::Connection` is a wrapper over [`LEAP_CONNECTION`](https://developer.leapmotion.com/documentation/v4/group___structs.html#struct_l_e_a_p___c_o_n_n_e_c_t_i_o_n).

This is the first and main object that must be created: it handles the connection between your application and the Leap Motion itself.

To be created, a connection doesn't actually need to have a Leap Motion detected: it will automatically be linked when plugged in and after polling the connection.

To check that it is currently on and tracking, check that the result of `Leapp::EventData::getType()`, recovered by calling `Leapp::Connection::poll()`, is equal to `Leapp::EventType::TRACKING`. If it is, congratulations: you're good to go!