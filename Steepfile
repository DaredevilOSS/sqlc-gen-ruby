target :gen do
	check "examples"
	signature "examples", "sig"

	# stdlib signatures for the types the generated code refers to (BigDecimal, Date, Time, IPAddr, Tempfile, Monitor; Set is core since RBS 4)
	library "bigdecimal", "date", "time", "ipaddr", "tempfile", "monitor"
end
