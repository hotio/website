---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag1174" onclick="CopyToClipboard('tag1174');return false;" class="tag-decoration">nightly</div><div id="tag12189" onclick="CopyToClipboard('tag12189');return false;" class="tag-decoration">nightly-cee6c87</div><div id="tag20070" onclick="CopyToClipboard('tag20070');return false;" class="tag-decoration">nightly-cd2d11f595713f86394a15e996252ed103a9a295</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/cee6c87a4b8e55aa4d8031d5af5b09f26d4ba138" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53205758935" target="_blank">2027-01-01 21:57:39</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27314" onclick="CopyToClipboard('tag27314');return false;" class="tag-decoration">release</div><div id="tag1498" onclick="CopyToClipboard('tag1498');return false;" class="tag-decoration">release-2574dbd</div><div id="tag16744" onclick="CopyToClipboard('tag16744');return false;" class="tag-decoration">release-5.2.1</div><div id="tag1423" onclick="CopyToClipboard('tag1423');return false;" class="tag-decoration">release-v5</div><div id="tag10729" onclick="CopyToClipboard('tag10729');return false;" class="tag-decoration">release-v5.2</div><div id="tag2048" onclick="CopyToClipboard('tag2048');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/2574dbdbfa8e1b7bf4177cf59aae27305c44d4a0" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53100727741" target="_blank">2027-01-01 06:29:00</a></td></tr>
<tr><td><div id="tag15024" onclick="CopyToClipboard('tag15024');return false;" class="tag-decoration">testing</div><div id="tag31409" onclick="CopyToClipboard('tag31409');return false;" class="tag-decoration">testing-1178f2c</div><div id="tag18788" onclick="CopyToClipboard('tag18788');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag5063" onclick="CopyToClipboard('tag5063');return false;" class="tag-decoration">testing-v5</div><div id="tag32013" onclick="CopyToClipboard('tag32013');return false;" class="tag-decoration">testing-v5.2</div><div id="tag32322" onclick="CopyToClipboard('tag32322');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/1178f2cdf7cd4d61a768c8850beaffd50fbc2c66" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/53100718722" target="_blank">2027-01-01 06:28:55</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
