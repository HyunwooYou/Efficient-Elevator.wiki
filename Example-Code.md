## Null

### 1. Null

- Null
      

	`public float moving() {`

		`if (persons.size() > 0 && this.floor % 10 == 0) { // 각 층에 도착하면`
			
			`// 내리는 사람이 있는지 판단. `
			`Boolean leavingPerson = persons.stream()`
					`.filter(p->p.getToFloor() == this.floor)`
					`.findFirst().isPresent();`
			
			`if(leavingPerson){`
				`leavePersons(); // 승객 내림	`
			`}									`
			
			
			`if (!persons.stream().anyMatch(p -> p.getPurpose() == this.state)) {`
				`// 지금 진행 중인 방향에 가는 사람이 아무도 없으면 다음 방향 설정함`
				`this.state = getDirection();`
			`}`
		`}`

		`// 가던 방향으로 계속 감`
		`if (State.UP == this.state) {`
			`if (this.floor >= ElevatorEngine.MAX_FLOOR) // 최대층 처리`
				`this.setState(State.STOP);`
			`else`
				`this.floor += speed;`
		`} else if (State.DOWN == this.state){`
			`if (this.floor <= ElevatorEngine.MIN_FLOOR) // 최소층 처리`
				`this.setState(State.STOP);`
			`else`
				`this.floor -= speed;`
		`}`

		`return this.floor;`
	`}`

### 2. Null
- Null

       Null
          Null
         
          Null
      Null

