#!/bin/bash

usage() {
    echo "Gebruik: rdp [gebruiker@]host [--domain DOMEIN | --workgroup WERKGROEP]"
    echo ""
    echo "  gebruiker@host    Verbind als 'gebruiker' met 'host' (standaard gebruiker: rykle)"
    echo "  --domain,    -d   Domein voor domeinaccounts"
    echo "  --workgroup, -w   Werkgroep voor lokale accounts (standaard: geen)"
    echo ""
    echo "Voorbeelden:"
    echo "  rdp 192.168.1.10"
    echo "  rdp rykle@192.168.1.10"
    echo "  rdp rykle@server --workgroup WORKGROUP"
    echo "  rdp rykle@server --domain BEDRIJF"
    exit 1
}

RDP_USER="rykle"
RDP_HOST=""
RDP_DOMAIN="WORKGROUP"

if [[ -z "$1" || "$1" == -* ]]; then
    usage
fi

if [[ "$1" == *@* ]]; then
    RDP_USER="${1%%@*}"
    RDP_HOST="${1##*@}"
else
    RDP_HOST="$1"
fi
shift

while [[ $# -gt 0 ]]; do
    case "$1" in
        --domain|-d)
            [[ -z "$2" ]] && { echo "Fout: --domain vereist een waarde"; usage; }
            RDP_DOMAIN="$2"; shift 2 ;;
        --workgroup|-w)
            [[ -z "$2" ]] && { echo "Fout: --workgroup vereist een waarde"; usage; }
            RDP_DOMAIN="$2"; shift 2 ;;
        --help|-h) usage ;;
        *) echo "Onbekende optie: $1"; usage ;;
    esac
done

FREERDP_OPTS=(
    /v:"$RDP_HOST"
    /u:"$RDP_USER"
    /sec:nla
    /gfx:AVC444
    /cert:ignore
    /f
    /smart-sizing
    /w:1920
    /h:1080
    /sound:sys:alsa
)

FREERDP_OPTS+=(/d:"$RDP_DOMAIN")

if flatpak list 2>/dev/null | grep -q "org.remmina.Remmina"; then
    echo "Verbinding maken via Remmina Flatpak FreeRDP..."
    flatpak run --command=xfreerdp org.remmina.Remmina "${FREERDP_OPTS[@]}"
else
    echo "Verbinding maken via native xfreerdp..."
    xfreerdp "${FREERDP_OPTS[@]}"
fi

