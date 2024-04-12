We want to iterate freely and never deal with [technical debt](https://en.m.wikipedia.org/wiki/Technical_debt) and [code rot](https://en.m.wikipedia.org/wiki/Code_rot).

### Evergreen

- We only integrate packages and infrastructure that are safe for the next years
- We prune unused packages and code, and stay up-to-date

### Indepent

- Our data is in an open format. No vendor lock-in or siloing
- We can switch each layer of our stack to an alternative provider. We adhere to conventional standards and don’t use technologies that chain us to a closed ecosystem
- Our tech stack is modular, and each module is replaceable
- We prefer free, open and libre source software over closed, patent-encumbered and paywalled software

### Simple

- We are choosing solutions that fit our needs and don’t add unnecessary complexity to the codebase
- Our code is declarative and easy to understand so that new developers feel welcome and motivated
- We are using as few packages as necessary. With simple and self-evident functionality, we copy the code into our own codebase instead of adding many small packages 
- We avoid duplicate functionality wherever possible

### Transparent

- We co-locate functionality where it makes sense, and priorize [cohesion](https://en.wikipedia.org/wiki/Cohesion_(computer_science)) over re-usability
- We strive for explicit single sources of truth
- We make state explicit by using strong types and pure function, and by avoiding side effects and mutability