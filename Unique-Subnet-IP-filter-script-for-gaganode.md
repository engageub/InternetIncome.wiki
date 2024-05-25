Gaganode requires unique IP from each subnet to have IP coefficient of 1. When two IP address from same subnet are used, the IP coefficient is reduced as mentioned in the following image.
Sometimes the overall reward is reduced when IP coefficient is low.
To keep consistent earnings, you will have to make sure the IP coefficient is 1 for each IP. 
If you already added two IPs from same subnet and deleted one IP, it can take upto 24 hours to reflect the new IP coefficient. 

![image](https://github.com/engageub/InternetIncome/assets/103608400/2a5ec032-2a2a-410e-a650-7cc9b9fb4c4b)




In order to filter out the IPs from same subnet, the following script can be used.
Just save this to .sh file and give permissions before running it.
Input file is proxies.txt and output file after filtering the proxies is saved to filtered_proxies.txt.
Copy the proxies from filtered_proxies.txt and use it. 


```
#!/bin/bash

# Input file containing proxies, each in the format protocol://USER:PASSWORD@IP:PORT or protocol://IP:PORT
input_file="proxies.txt"

# Output file for sorted and filtered proxies
output_file="filtered_proxies.txt"

# Regular expression to match IP addresses
ip_regex='([0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3})'

# Sort proxies by IP address
sort_proxies() {
    awk -v ip_regex="$ip_regex" 'match($0, ip_regex) { ip=substr($0, RSTART, RLENGTH); print ip, $0 }' "$input_file" | sort -n | awk '{$1=""; print $0}'
}

# Filter out duplicates based on IP address
filter_proxies() {
    last_subnet=""
    while IFS= read -r line; do
        # Extract IP from the line
        ip=$(echo "$line" | grep -E -o "$ip_regex")

        # Determine the subnet of the current IP
        current_subnet=$(echo "$ip" | awk -F. '{print $1 "." $2 "." $3}')

        # Print the line if it's the first occurrence of the subnet
        if [ "$current_subnet" != "$last_subnet" ]; then
            echo "$line"
            last_subnet="$current_subnet"
        fi
    done
}

# Check if input file exists
if [ ! -f "$input_file" ]; then
    echo "Input file '$input_file' not found."
    exit 1
fi

# Sort proxies and filter duplicates
sort_proxies | filter_proxies > "$output_file"

echo "Proxies sorted based on IP address, duplicates removed, and saved to '$output_file'."
```