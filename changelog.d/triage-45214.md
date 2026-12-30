### Fixed

- An agent can now stop a thread that it started in another agent when that thread does not end, for example because a
  command still runs. It also gets the last answer that the other agent wrote there. Before, only you could stop such a
  thread, and the answer did not arrive. Threads that you started, or that you also wrote in, continue.
