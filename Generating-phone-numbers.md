# Generating phone numbers:

```
if result['phone_number'] and result['phone_number'] ~= "" then
	PlayerData[player].phone_number = tostring(result['phone_number'])
else
        SetAvailablePhoneNumber(player)
end

[...]

function SetAvailablePhoneNumber(player)
	-- Generate a random phone number
	local phone_number = "555"..tostring(math.random(100000, 999999))

	local query = mariadb_prepare(sql, "SELECT id FROM accounts WHERE phone_number = ?;",
		phone_number)

	mariadb_async_query(sql, query, OnPhoneNumberChecked, player, phone_number)
end

function OnPhoneNumberChecked(player, phone_number)
	if (mariadb_get_row_count() == 0) then
		-- If phone number is available
		local query = mariadb_prepare(sql, "UPDATE accounts SET phone_number = ? WHERE id = ?", phone_number, PlayerData[player].accountid)

		PlayerData[player].phone_number = phone_number

		mariadb_async_query(sql, query)
	else
		-- Retry with a new phone number if the generated one is already allowed to another account
		GetAvailablePhoneNumber(player)
	end
end
```