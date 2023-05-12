html,
body {
  height:100%;
}


  body {
  background-color: #3d4159;
/*     background-image: url(mountain.jpg); */
/*     background-size: cover; */
/*     background-position: center; */
/*     background-repeat: no-repeat; */
/*     position:relative; */
  }

.baz ul {
  display:flex;
  flex-direction: column;
  align-items: flex-end;
  color: #7587A1;
}

h3 {
color: white;
  font-size: medium;
  font-family: Arial, Helvetica, sans-serif;
  font-weight: bold;
}

a {
  color: white;
  font-size: medium;
  font-family: Arial, Helvetica, sans-serif;
  font-weight: bold;
}

.outer-box {
	display: flex;
	flex-direction: row;
	background-color: red;
}
.box-left {
	display: flex;
	flex-direction: column;
	background-color: green;
	flex-basis: 67%;
	padding: 15px 30px;
}
.box-right {
	display: flex;
	background-color: yellow;
	flex-grow: 1;
}

.form-row {
	display: flex;
	flex-direction: row;	
}

.form-row .label {
	display: flex;
	flex-basis: 20%;
}

.form-row .form-field {
	display: flex;
	flex-grow: 1;
}

.form-row .form-field input {
	width: 100%;
}

.main-head {
  height: 30px;
  font: bolder;
  font-family: sans-serif;
  font-size: 1.5rem; 
  color: white;
  margin-left: 15px;
  padding-left: 15px;
  margin-top: 30px;
}

input, .advanced-text {
  border: black;
  border-style:groove;
}