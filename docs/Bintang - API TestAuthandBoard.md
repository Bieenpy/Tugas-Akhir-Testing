GET member me 
pm.test("Status code 200", () => pm.response.to.have.status(200)); 
pm.test("Response time < 3000 ms", () => pm.expect(pm.response.responseTime).to.be.below(3000)); 
pm.test("Ada username", () => pm.expect(pm.response.json()).to.have.property("username"));

GET detail board 
pm.test("Status code 200", () => pm.response.to.have.status(200)); pm.test("Response time < 3000 ms", () => 
pm.expect(pm.response.responseTime).to.be.below(3000)); 
pm.test("Nama board sesuai", () => pm.expect(pm.response.json().name).to.eql("QA Group Board"));

PUT update 
pm.test("Status code 200", () => pm.response.to.have.status(200)); 
pm.test("Response time < 3000 ms", () => pm.expect(pm.response.responseTime).to.be.below(3000)); 
pm.test("Description Changed", () => pm.expect(pm.response.json().desc).to.eql("Description from Postman"));

GET all list in board 
pm.test("Status code 200", () => pm.response.to.have.status(200)); p
m.test("Response time < 3000 ms", () => 
pm.expect(pm.response.responseTime).to.be.below(3000)); pm.test("Response array & list available", () => { const j = pm.response.json(); pm.expect(j).to.be.an("array"); pm.expect(j.length).to.be.above(0); });

GET board without token 
pm.test("Denied (400/401)", () => pm.expect(pm.response.code).to.be.oneOf([400,401]));
