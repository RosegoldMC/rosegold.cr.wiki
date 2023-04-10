Place in the start of the Packet#read methods

    fixture_name = {{@type}}.name.underscore.split(":").last + ".mcpacket"
    File.write(File.join(__DIR__, "../../../../spec/fixtures/packets/clientbound/#{fixture_name}"), packet.gets_to_end)
    packet.seek(0)
    exit 0 # optional, if omitted will proceed normally, if present will exit the script
