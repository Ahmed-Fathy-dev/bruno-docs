<div dir="rtl">

# Test Scripts

## الأساس

في الـ post-response script، بتستخدم دالة `test()` مع الـ Chai assertions:

```javascript
test("Test description here", function() {
  // Chai assertions هنا
  expect(something).to.equal(expectedValue);
});
```

---

## Chai Assertions الأساسية

### Equal / Not Equal

```javascript
test("Status is 200", function() {
  expect(res.getStatus()).to.equal(200);
});

test("Status is not 404", function() {
  expect(res.getStatus()).to.not.equal(404);
});
```

---

### Type Checking

```javascript
test("Body is an array", function() {
  expect(res.getBody()).to.be.an("array");
});

test("User ID is a number", function() {
  expect(res.getBody().id).to.be.a("number");
});

test("Name is a string", function() {
  expect(res.getBody().name).to.be.a("string");
});
```

---

### Property Existence

```javascript
test("User has required fields", function() {
  const user = res.getBody();
  expect(user).to.have.property("id");
  expect(user).to.have.property("email");
  expect(user).to.have.property("name");
});

test("User does not have password field", function() {
  const user = res.getBody();
  expect(user).to.not.have.property("password");
});
```

---

### Numbers

```javascript
test("Count is positive", function() {
  expect(res.getBody().count).to.be.greaterThan(0);
});

test("Page is at least 1", function() {
  expect(res.getBody().page).to.be.at.least(1);
});

test("Response time under 3 seconds", function() {
  expect(res.getResponseTime()).to.be.lessThan(3000);
});
```

---

### Strings

```javascript
test("Email format is valid", function() {
  const email = res.getBody().email;
  expect(email).to.include("@");
  expect(email).to.match(/^[^\s@]+@[^\s@]+\.[^\s@]+$/);
});

test("URL starts with https", function() {
  expect(res.getBody().website).to.match(/^https?:\/\//);
});
```

---

### Arrays

```javascript
test("Posts array is not empty", function() {
  const posts = res.getBody();
  expect(posts).to.be.an("array");
  expect(posts).to.have.length.greaterThan(0);
});

test("Array has exactly 10 items", function() {
  expect(res.getBody()).to.have.lengthOf(10);
});

test("Tags include required tag", function() {
  expect(res.getBody().tags).to.include("featured");
});
```

---

## مثال شامل: Get All Posts

```javascript
script:post-response {
  const { expect } = require("chai");

  test("Status is 200", function() {
    expect(res.getStatus()).to.equal(200);
  });

  test("Response is an array", function() {
    expect(res.getBody()).to.be.an("array");
  });

  test("Array has 100 posts", function() {
    expect(res.getBody()).to.have.lengthOf(100);
  });

  test("First post has required fields", function() {
    const post = res.getBody()[0];
    expect(post).to.have.all.keys("id", "userId", "title", "body");
  });

  test("Post IDs are numbers", function() {
    const post = res.getBody()[0];
    expect(post.id).to.be.a("number");
    expect(post.userId).to.be.a("number");
  });

  test("Response time is acceptable", function() {
    expect(res.getResponseTime()).to.be.lessThan(5000);
  });
}
```

---

## مثال: Create Post Test

```javascript
script:post-response {
  const { expect } = require("chai");

  test("Created successfully", function() {
    expect(res.getStatus()).to.equal(201);
  });

  test("Returned new post with ID", function() {
    const body = res.getBody();
    expect(body).to.have.property("id");
    expect(body.id).to.be.a("number");
  });

  test("Title matches what was sent", function() {
    expect(res.getBody().title).to.equal("My Post Title");
  });

  // Save ID for next request
  if (res.getStatus() === 201) {
    bru.setVar("createdPostId", res.getBody().id);
  }
}
```

---

## Conditional Tests

```javascript
script:post-response {
  const { expect } = require("chai");
  const body = res.getBody();

  test("Paginated response structure", function() {
    if (body.meta) {
      // Paginated response
      expect(body.data).to.be.an("array");
      expect(body.meta).to.have.property("total");
      expect(body.meta).to.have.property("current_page");
    } else {
      // Direct array response
      expect(body).to.be.an("array");
    }
  });
}
```

---

## طباعة نتائج مفيدة

```javascript
script:post-response {
  const { expect } = require("chai");
  const body = res.getBody();

  test("User login successful", function() {
    expect(res.getStatus()).to.equal(200);
    expect(body).to.have.property("token");
    console.log("Token received:", body.token.substring(0, 20) + "...");
  });
}
```

---

← [Assertions](02-assertions.md) | [Data-Driven Testing](04-data-driven-testing.md) →

</div>
