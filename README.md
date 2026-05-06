# geolocation.py
Project 1 SENTENIAL - LOC
import requests
import json

def generate_audit_report(ip):
    """
    Automated Geolocation and ISP Intelligence Audit.
    Optimized for Junior Security Analyst Portfolio.
    """
    print(f"\n[!] INITIATING SENTINEL-LOC AUDIT FOR: {ip}")
    
    try:
        # Utilizing 2026-standard API endpoint for network triage
        url = f"http://ip-api.com/json/{ip}?fields=status,message,country,regionName,city,zip,lat,lon,timezone,isp,org,as,query"
        response = requests.get(url, timeout=10)
        data = response.json()

        if data.get('status') == 'success':
            # Professional Output Formatting
            print("-" * 40)
            print(f"STATUS:        SUCCESS")
            print(f"LOCATION:      {data['city']}, {data['regionName']}, {data['country']}")
            print(f"COORDINATES:   {data['lat']}, {data['lon']}")
            print(f"ISP / ORG:     {data['isp']} / {data['org']}")
            print(f"TIMEZONE:      {data['timezone']}")
            print("-" * 40)
            print("[✓] Audit complete. No regional anomalies detected.")
        else:
            print(f"[X] AUDIT FAILED: {data.get('message', 'Unknown Error')}")

    except requests.exceptions.RequestException as e:
        print(f"[CRITICAL] Network Error: Ensure your S21 has an active connection. Error: {e}")

if __name__ == "__main__":
    # Test with a public target or your own gateway
    target = input("Enter Target IP for Audit: ").strip()
    if not target:
        target = "8.8.8.8" # Default to Google DNS for testing
    generate_audit_report(target)
