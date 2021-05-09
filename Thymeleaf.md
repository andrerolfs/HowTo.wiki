# Iterating A List Of Lists In A Table

    <tr th:each="entity: ${entities}">
        <th:block th:each="i: ${#numbers.sequence(0,entity.size()-1)}">
            <td th:text="${entity.get(i)}"/>
        </th:block>
    </tr>