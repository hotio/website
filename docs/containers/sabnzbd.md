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
<tr><td><div id="tag24866" onclick="CopyToClipboard('tag24866');return false;" class="tag-decoration">nightly</div><div id="tag2071" onclick="CopyToClipboard('tag2071');return false;" class="tag-decoration">nightly-9bd46d5</div><div id="tag5751" onclick="CopyToClipboard('tag5751');return false;" class="tag-decoration">nightly-2a45643b7a47279428de7ba44d4fb8783c5bd4de</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/9bd46d5196059c9fd0e4011e5a5674119d2e7b5f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46914704325" target="_blank">2026-12-02 15:26:54</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag7198" onclick="CopyToClipboard('tag7198');return false;" class="tag-decoration">release</div><div id="tag11187" onclick="CopyToClipboard('tag11187');return false;" class="tag-decoration">release-66a2a5d</div><div id="tag21422" onclick="CopyToClipboard('tag21422');return false;" class="tag-decoration">release-5.1.3</div><div id="tag29973" onclick="CopyToClipboard('tag29973');return false;" class="tag-decoration">release-v5</div><div id="tag14414" onclick="CopyToClipboard('tag14414');return false;" class="tag-decoration">release-v5.1</div><div id="tag29651" onclick="CopyToClipboard('tag29651');return false;" class="tag-decoration">release-v5.1.3</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/66a2a5dc0ef176eef106bf188376d0ca1f35687d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46717331735" target="_blank">2026-12-01 18:39:35</a></td></tr>
<tr><td><div id="tag16031" onclick="CopyToClipboard('tag16031');return false;" class="tag-decoration">testing</div><div id="tag32215" onclick="CopyToClipboard('tag32215');return false;" class="tag-decoration">testing-5777db8</div><div id="tag27401" onclick="CopyToClipboard('tag27401');return false;" class="tag-decoration">testing-5.2.0RC3</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5777db8241f2c1db485994eefc85cdf298c53e9e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/46717342102" target="_blank">2026-12-01 18:39:39</a></td></tr>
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
