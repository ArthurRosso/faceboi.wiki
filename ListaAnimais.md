<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="http://www.thymeleaf.org">

	<head>
		<meta charset="UTF-8"/>
		<meta name="viewport" content="width=device-width" />
		<title>Lista de Animais</title>
		<link th:href="@{/webjars/bootstrap/css/bootstrap.min.css}" rel="stylesheet"/>
		<link th:href="@{/webjars/bootstrap/css/bootstrap-theme.min.css}" rel="stylesheet"/>
	</head>

	<body>
		<div class="panel panel-default" style="margin: 10px">
			<div class="panel-heading">
				<h1 class="panel-title">Lista de animais</h1>
			</div>
			<div class="panel-body">
				<form class="form-inline" method="POST" th:object="${animal}" th:action="@{/animais}" style="margin: 20px 0">
					<div class="form-group">
						<input type="text" class="form-control" placeholder="Id" th:field="*{id}"/>
						<input type="text" class="form-control" placeholder="Nome" th:field="*{name}"/>
						<input type="text" class="form-control" placeholder="Peso" th:field="*{weight}"/>
						<input type="text" class="form-control" placeholder="Tipo" th:field="*{kind}"/>
						<input type="text" class="form-control" placeholder="Raça" th:field="*{species}"/>
						<input type="text" class="form-control" placeholder="Dt. Nasc" th:field="*{birthday}"/>
						<button type="submit" class="btn btn-primary">Adicionar</button>
					</div>
				</form>
				<table class="table">
					<thead>
						<tr>
							<th>Id</th>
							<th>Nome</th>
							<th>Peso</th>
							<th>Tipo</th>
							<th>Raça</th>
							<th>Dt. Nasc</th>
						</tr>
					</thead>
					<tbody>
						<tr th:each="animal : ${animais}">
							<td th:text="${animal.id}"></td>
							<td th:text="${animal.name}"></td>
							<td th:text="${animal.weight}"></td>
							<td th:text="${animal.kind}"></td>
							<td th:text="${animal.species}"></td>
							<td th:text="${animal.birthday}"></td>
						</tr>
					</tbody>
				</table>
			</div>
		</div>
		<script th:src="@{/webjars/jquery/jquery.min.js}"></script>
		<script th:src="@{/webjars/bootstrap/js/bootstrap.min.js}"></script>
	</body>
</html>